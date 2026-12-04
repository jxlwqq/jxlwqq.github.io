---
layout: post
title: "云原生企业级 AI Agent 平台架构设计"
date: 2026-12-04 15:20:00 +0800
categories: ai agent architecture platform
description: "以 Session 为最小调度单元的企业级 AI Agent 平台架构设计：Manager 提供会话流接口、Agent Sandbox 热池与冷热分层镜像、基于 agentgateway 收口 LLM/MCP/A2A/零信任出口，以及三阶段长期记忆。"
---

* TOC
{:toc}

> 2026 年 5 月，我在[《像编排容器一样编排 Session：企业级 AI Agent 平台核心架构》]({% post_url 2026-05-16-enterprise-agent-platform-architecture %})一文中介绍了现行架构。本文记录了我对企业级 AI Agent 平台整体架构的重新思考。

在单机环境跑通一个 Coding Agent，核心循环几百行代码就够了。一旦放到企业内部支撑多团队并发使用，真正的工程复杂度全在推理循环之外：几百个长周期会话怎么低延迟隔离调度、主控服务滚动发版后客户端怎么接着看任务进度、公司存量非标接口怎么安全暴露给模型、跨团队异构 Agent 怎么互相调用，以及沙箱访问外网怎么按不同 Agent 做域名级管控。

这套平台架构把 `Session` 当作最小调度单元，整体分层参考 Kubernetes 编排容器的思路：由 Agent Manager 统一负责调度和会话事件订阅，沙箱层用预热池即用即毁和冷热分层统一镜像管理算力与环境，节点内由 `Agentlet` 以统一协议纳管多类成熟 Runtime / Harness，外围通过一套无状态 Rust 流量网关把大模型推理（LLM）、工具调用（MCP）、跨 Agent 协同（A2A）和沙箱公网出口（Egress）四类流量全部收口，再配合三阶段介入的长期记忆服务构成完整体系。

## 一、整体分层架构

![云原生企业级 AI Agent 平台架构](/assets/images/enterprise-ai-agent-platform-architecture/architecture-overview.png)

各层之间只通过标准网络协议或 Kubernetes CRD 交互，不共享底层数据库。对照 Kubernetes 的核心概念，各层职责边界如下：

| 层级 | 核心组件 | Kubernetes 类比 | 核心职责 |
| --- | --- | --- | --- |
| 入口与接入层 | `Agent Web` / `Agent CLI` / `Agent SDK` / `A2A Endpoint` | Dashboard / `kubectl` / Client SDK / Service Ingress | 承接网页交互、命令行管理、业务系统集成以及跨团队异构 Agent 的标准 A2A 调用 |
| 会话管理层 | `Agent Manager` | API Server 与 Scheduler | 管理资产、权限和沙箱调度，向客户端提供会话 API 与 SSE 订阅，近期事件保存在 Redis Streams 中 |
| 弹性沙箱层 | `Agent Sandbox`（`v1beta1`） | Node / 隔离算力底座 | 基于 `kubernetes-sigs/agent-sandbox` 管理预热即用即毁池、挂起保卷专属池与 `runc` / `Kata` 分级运行时 |
| 运行时层 | `Agentlet` + 多 Runtime / Harness + 冷热分层 All-in-One 镜像 | `kubelet` + CRI + `containerd` 分层镜像 | 通过 ACP 协议与 SDK 垫片在同一镜像内纳管 `Claude Code`、`Codex`、`OpenCode`，共享统一算力池且切换引擎零迁移 |
| 统一流量网关层 | `Agent Gateway`（基于 `agentgateway`）+ `Legacy API Adapter` | 统一南北/东西向数据面网关 | 一套无状态 Rust 网关收口 LLM、MCP、A2A 与沙箱 `CONNECT` 外网出口，适配层完成存量非标接口转换 |
| 记忆服务层 | `Agent Memory` | Agent 专属状态扩展 | 分会话前预拉取、运行中经网关读写、会话后 `Dream` 异步整理三阶段提供跨会话长期记忆 |

## 二、入口层与主控层

### 2.1 四类接入形态

平台在最上层提供四种接入入口，权限校验与租户隔离统一沉在后端处理：

- `Agent Web` 面向研发与业务人员，负责 Agent 编排、Skills 与工具资产管理、多轮对话交互以及高危操作审批。
- `Agent CLI` 采用 `kubectl` 风格的命令行交互，方便开发者在本地终端或自动化流水线里直接声明式管理平台资源、发起会话。
- `Agent SDK` 供企业内部业务系统集成，封装会话创建、流式订阅与状态查询，支持将终端用户的业务身份安全透传给下游链路。
- `A2A Endpoint` 将平台托管的任意已发布 Agent 自动映射为符合 A2A 规范的标准服务端点，供外部团队或其他框架构建的 Agent 直接发现与委派任务。

### 2.2 平台 API 的职责

平台 API 随 `Agent Manager` 一起部署。Web、CLI 和 SDK 共用同一套 HTTP 接口。入站 A2A 请求先经过 `Agent Gateway` 鉴权和路由，再由 Manager 将 A2A 操作映射为同一套会话操作。

Manager 的 API 层验证调用身份、解析租户上下文、校验参数，并把请求交给进程内的业务逻辑。业务逻辑检查调用者对目标资源的权限，决定是否允许创建会话、追加消息或批准某次工具调用。各入口共用这些检查。Agent 定义、版本、Skills 和工具授权也通过 Manager 的管理 API 维护。

以发起任务为例，客户端调用 `POST /sessions`。Manager 校验该用户能否使用目标 Agent，记录会话并返回会话 ID，随后调度沙箱。客户端用 `GET /sessions/{id}/events` 订阅进度；Manager 校验该会话的读取权限，再建立 SSE 连接。断线后重新订阅同一个会话，不会再次创建任务。

平台 API 与工具 API 分开处理。用户在 Web 上配置某个工具的使用权限，请求进入 Manager；沙箱实际调用该工具时，请求进入 Agent Gateway，由网关执行调用授权，存量非标准接口再由 Legacy API Adapter 转换。

### 2.3 Agent Manager 与会话事件

会话管理层只部署一个应用服务 `Agent Manager`。它管理 Agent 配置、工具权限和沙箱调度，同时向客户端提供会话 API 和 SSE 订阅接口。所有副本运行同一份代码。近期会话事件保存在共享 Redis 的 Streams 中，无需另建事件总线服务。

`Agentlet` 通过经过身份认证的控制连接向 Manager 上报文本增量、工具调用和执行结果，不直接访问 Redis。Manager 按 Session 写入事件，再将 Redis 返回的事件 ID 作为 SSE 的 `id` 发给客户端。用于历史检索的事件由 Manager 的后台任务异步归档至 Elasticsearch。

Manager 滚动发布时，沙箱中的执行进程继续运行，客户端的 SSE 连接和 Agentlet 的控制连接可能短暂断开。Agentlet 重连后按会话内序号补报尚未确认的事件，Manager 按该序号去重。客户端携带 `Last-Event-ID` 重连后，任一 Manager 副本校验会话访问权限，并从该 ID 之后继续读取。游标已超出保留窗口时，接口明确提示客户端重新加载会话历史。

用户在执行中补充的指令由 Manager 经控制连接交给 Agentlet，在当前工具步结束后生效。高风险操作进入待审批状态，Manager 持久化审批决定并绑定具体工具调用，再通知 Agentlet 继续或取消。客户端重放事件只更新界面，不触发工具执行。

## 三、沙箱与运行时层：弹性算力池、ACP 收敛与统一镜像

### 3.1 基于 agent-sandbox 的三级算力池与分级隔离

Kubernetes 原生的 `Deployment` 面向无状态对等副本，缺少单实例稳定网络身份与独立工作目录；`StatefulSet` 按固定序号逆序缩容，难以单独回收中间某个刚结束任务的空闲实例。

平台采用 Kubernetes SIG Apps 孵化的开源项目 [`kubernetes-sigs/agent-sandbox`](https://github.com/kubernetes-sigs/agent-sandbox)（`v1beta1`）作为沙箱编排底座，通过 `SandboxTemplate`、`SandboxWarmPool` 和 `SandboxClaim` 声明式原语构建三类算力池：

- `ephemeral-warm`（默认预热池）：承接日常对话、代码审查和线上排障。`SandboxWarmPool` 预先拉起一批完成启动与注册的空闲 Pod；新会话到达时通过 `SandboxClaim` 秒级独占认领一个现成实例，单会话独占单 Pod，在会话结束或空闲超时后直接销毁（Destroy-after-use），由预热池自动补充干净副本。
- `stateful-dedicated`（长周期专属池）：面向需要长期保留数 GB 代码仓、编译缓存和中间产物的重度研发场景，每个 `Sandbox` 挂载独立 PVC。当会话空闲超过设定阈值（如 30 分钟）时，`Agent Manager` 将 `Sandbox` 的 `operatingMode` 切为 `Suspended`，控制器随即销毁计算 Pod 释放 CPU 与内存，仅保留底层磁盘卷；下次用户发来消息时切回 `Running` 重新挂载恢复。
- `airgapped`（断网高密池）：面向高敏财务或核心经营数据分析，模板级网络策略禁用公网出口，仅保留集群内 DNS、Agentlet 控制连接和获准的内部网关路由。

为匹配 `SandboxWarmPool` 的模板一致性要求，`SandboxClaim` 本身保持纯静态规格；与当次会话绑定的短期网关令牌、端点地址和动态 Skills，统一在认领成功后经由 `Agentlet` 的控制面长连接动态下发，确保预热池始终直接命中现成实例。

在容器内核隔离上，平台按任务风险等级配置 `SandboxTemplate` 的 Kubernetes `RuntimeClass`：内部可信员工的常规办公与研发辅助使用默认的 `runc`，兼顾高密度与低损耗；涉及运行外部不可信代码、解析未知来源文档或公网抓取的任务，自动调度至 `Kata Containers` 强隔离池，利用轻量级虚拟机内核边界保护宿主机安全。

### 3.2 Agentlet 与成熟 Runtime / Harness 纳管

`Agent Sandbox` 拉起容器后，跑在沙箱内负责跟 Agent Manager 通信的是节点代理 `Agentlet`。就像 `kubelet` 通过 CRI 屏蔽底层容器运行时差异一样，`Agentlet` 以 ACP（Agent Client Protocol）作为统一交互抽象，在沙箱内纳管 `Claude Code`、`Codex` 和 `OpenCode`：`OpenCode` 等原生支持 ACP 的引擎直接对接，`Claude Code` 和 `Codex` 则通过 `Agentlet` 内置的轻量 SDK 垫片转换成统一事件流接入。

平台直接纳管这些成熟 Runtime / Harness，主要基于四点设计考量：

- 模型与原厂 Harness 联合优化：`Claude Code` 和 `Codex` 的工具 Schema、错误恢复节奏、Prompt Cache 断点布局与上下文压缩策略，都跟各自的底座模型做过联合训练，在几十轮复杂任务中具备稳定的执行表现与高缓存命中率。
- 本地与云端配置一致：研发人员在本地调通的 `CLAUDE.md`、`AGENTS.md`、Skills、Hooks 和指令习惯，迁移到云端沙箱后无需改写即可按一致行为运行。
- 聚焦平台核心能力：文件局部编辑容错、PTY 终端会话保活、超大标准输出截断以及新模型特性的适配由上游 Runtime 持续演进，平台得以集中精力建设弹性调度、安全隔离、统一流量网关与长期记忆。
- 保留底层可插拔性：上层控制面和前端只对接 `Agentlet` 与标准事件格式，不被单一模型厂商绑定；遇到固定流程、极低延迟的垂直场景，也可以随时将轻量自研引擎作为新 Runtime 接入共存。

### 3.3 统一 All-in-One 镜像与 OCI 冷热分层

沙箱容器采用单一的 All-in-One 统一镜像：同一个镜像内预装通用开发与数据分析环境、`Agentlet` 以及 `Claude Code`、`Codex`、`OpenCode` 三个 Runtime。全平台共享同一套 `SandboxWarmPool` 模板，用户在后台切换 Agent 的底层引擎或增减各类 Skill 时，专属 `Sandbox` 无需重建或迁移挂载卷，`Agentlet` 在原容器内下一轮直接拉起目标 CLI 进程即可生效。

镜像构建利用 OCI / `containerd` 的内容寻址分层机制做冷热分离：

- 底层常驻重依赖层（数 GB）：将操作系统基础库、主流语言编译工具链、Python 科学计算栈和无头浏览器置于最底层，按月低频更新，集群所有宿主机节点的 `containerd` 长期本地缓存命中。
- 顶层高频运行时薄层（百 MB 级）：最后一道构建层仅写入 `Agentlet` 与三家 Agent CLI 二进制。升级任一 CLI 或发布 `Agentlet` 更新时，CI 秒级复用底包缓存完成构建，宿主机拉取新镜像只需下载顶层百 MB 增量层，预热池在后台滚动替换空闲副本即可平滑生效。
- 会话动态配置层：沙箱被认领后，由 `Agentlet` 在内存文件系统或工作目录实时写入当次会话的 `CLAUDE.md`、`AGENTS.md`、Skills 脚本及短期访问令牌，随沙箱销毁一并清空。

## 四、四合一流量网关：基于 agentgateway 收口全部进出流量

沙箱内的 Agent 与外部世界发生的所有通信可以归纳为四类流量：调用大模型（LLM）、调用内部业务工具（MCP）、委派其他专业 Agent（A2A），以及受控访问公网资源（HTTP/HTTPS Egress）。

平台引入 Linux Foundation 旗下的开源 Rust 项目 [`agentgateway`](https://github.com/agentgateway/agentgateway) 构建统一的无状态数据面 `Agent Gateway`，用同一套高性能网关收口全部四类流量。沙箱对外访问共用同一枚执行级短期令牌，会话结束或异常中止时一处吊销即可毫秒级切断全部外部通道；控制面管理后台与凭据库则统一留在 `Agent Manager` 中，通过 xDS 动态配置与外部鉴权扩展驱动网关。

### 4.1 LLM 推理网关：沙箱零密钥、无损透传与多渠道容灾

`Agent Gateway` 的 `llm` 模块在沙箱与上游模型供应商之间承担统一推理入口：

- 沙箱彻底零厂商密钥：`Agentlet` 启动底层 Runtime 时，将 `ANTHROPIC_BASE_URL` 与 `OPENAI_BASE_URL` 统一指向集群内的 `Agent Gateway`，请求头仅携带 `Agent Manager` 为本次执行签发的短期令牌。真实的 `Anthropic`、`OpenAI`、`Gemini` 密钥，云端 `AWS Bedrock`、`Vertex`、`Azure` IAM 角色凭据，以及内网私有化 `vLLM` 地址全部封装在网关内部完成注入。
- 协议无损透传与多源容灾：网关对模型请求采用 Passthrough 解析策略，只读取路由与计费必需字段，将 `thinking`、`reasoning_effort` 及各类扩展请求头原样透传，完整兼容各家原厂 CLI 的原生特性，同时支持跨厂商协议转换。同一逻辑模型背后可配置多优先级渠道（如直连渠道为主、云厂商托管同款模型兜底），通过 CEL 健康判据（`response.code >= 500 || response.code == 429`）自动驱逐瞬时限流或故障节点，保障长周期任务连续稳定；配合 `virtualModels` 条件与权重路由，可按预算等级自动分流经济模型与旗舰模型，或平滑完成新模型灰度。
- 真实 Token 限流、缓存注入与流式脱敏：网关内置 `type: tokens` 多维令牌桶按实际消耗的输入输出 Token 精确扣减配额，通过 `promptCaching` 策略自动为上游模型注入缓存断点并统一跨厂商统计口径；同时在请求与 SSE 流式响应双阶段执行 `promptGuard` 检查（内置邮箱、手机号、信用卡识别及自定义密钥正则拦截，支持挂接外部内容安全服务），阻断工作区代码密钥或客户敏感信息外发。

### 4.2 MCP 工具网关与存量非标接口适配

企业内部工具接入既要连接标准化的 MCP Server，又要兼容大量存量业务微服务。平台采用“Rust 高速协议网关 + 轻量非标协议适配层”的分工结构，工具目录、分类分级、上线审批以及用户/Agent 外部凭据库统一由 `Agent Manager` 管理：

- 标准 MCP 与规范 OpenAPI 直连 `Agent Gateway`：网关原生支持 MCP Streamable HTTP 与 SSE 传输代理、多上游 MCP Server 虚拟聚合（Multiplexing，可通过 CEL 条件按会话上下文动态裁剪参与聚合的后端），并支持直接加载规范的 OpenAPI v3 Schema 自动映射为标准 MCP Tool。权限校验在网关层通过 CEL `mcpAuthorization` 直接完成，同时作用于 `tools/list` 的工具列表过滤与 `tools/call` 的调用拦截；下游认证通过内置的 RFC 8693 `oauthTokenExchange` 将调用方身份安全换算为目标微服务的短期访问令牌。
- 存量非标微服务经 `Legacy API Adapter` 接入：针对内部采用 `FORM` / `MULTIPART` 编码、HTTP 200 内嵌业务错误码、需要用 `JSONPath` 对大体积响应做字段裁剪以节省上下文，或涉及内部 JWE 加解密与私有 RPC 的存量接口，平台部署一层无状态的轻量 `Legacy API Adapter` 专门负责协议转换与响应瘦身，并作为标准上游 MCP Target 挂接在 `Agent Gateway` 之后。规范服务直连网关，存量异构接口由适配层统一完成协议转换。

### 4.3 A2A 跨 Agent 联邦协同

大型组织里的专业 Agent 往往由不同部门基于各自擅长的技术栈建设：除了平台托管的研发与运维 Agent，法务、财务或客服团队也可能用 LangGraph 或自研框架运行着垂直领域 Agent。

平台基于 `Agent Gateway` 内置的 A2A 协议感知层（同时兼容 A2A v0.3 与 v1.0 规范）实现跨团队异构 Agent 的受控协同：

- Agent Card 自动重写防绕过：当调用方访问 `GET /.well-known/agent-card.json`（或 `/.well-known/agent.json`）拉取目标 Agent 元数据时，`Agent Gateway` 自动将返回卡片中的 `url` 或 `supportedInterfaces[].url` 重写为网关统一路由地址，确保后续所有 `message/send`、`message/stream` 请求强制经过网关受控。
- 跨 Agent 鉴权、委托身份透传与追踪：网关在代理 A2A JSON-RPC 请求时自动识别调用方法，并从响应载荷提取跨轮会话关联的 `a2a.context.id`、返回类型及 `a2a.task.state`（包括 HTTP 200 响应体内的 JSON-RPC 错误码），统一接入分布式追踪。路由策略结合 JWT/SPIFFE 身份与 CEL 访问控制，限定允许互相委派的 Agent 拓扑关系，并通过 OBO（On-Behalf-Of）令牌交换传递原始发起用户的受限权限，保障调用链权限边界收敛。
- 平台托管 Agent 原生对齐 A2A 状态机：`Agent Manager` 根据平台内已发布 Agent 的描述与 Skills 自动生成标准 Agent Card，入站 A2A 请求经网关验权后转发到 `Agent Manager` 的会话接口。被委派的子 Agent 运行在各自独立的沙箱与网络策略中，会话状态与 A2A `Task` 状态直接映射：`working` 对应沙箱执行中，`input-required` 对应高危操作等待人工确认，`completed` 与 `failed` 对应执行收尾。网关与调度层同时校验调用链剩余跳数上限（Hop Limit，如最多 3 跳）并共享同一笔任务预算，约束多 Agent 调用深度。

### 4.4 沙箱零信任动态外网出口（Egress）

不同业务场景的 Agent 对公网访问有着不同的边界要求，例如研发 Agent 需要访问 `api.github.com` 与 `pypi.org` 拉取开源依赖，而财务分析 Agent 必须禁止连接任何外部公网域名。平台不依赖特定 CNI 插件的七层能力，通过“Kubernetes 原生三四层围栏 + `Agent Gateway` 七层身份感知 `HTTP CONNECT` 隧道”双层联动实现按 Agent 个性化的零信任公网出口：

第一层是宿主机三四层网络围栏。所有 `SandboxTemplate` 默认设置 `automountServiceAccountToken: false`，并自动绑定托管的原生 `NetworkPolicy`，封死沙箱 Pod 对公网及集群内网的一切直连出站流量，仅放行集群 CoreDNS（53 端口）、`Agent Gateway` 的监听端口和 Manager 专供 Agentlet 使用的双向认证控制端口；同时在集群准入控制层启用原生 `ValidatingAdmissionPolicy`，确保所有创建的沙箱 Pod 均携带完整网络隔离策略，从节点网卡层阻断任何绕过代理的直连尝试。

第二层是 `Agent Gateway` 的七层动态域名裁决。会话启动时，`Agentlet` 为运行时子进程注入携带当次执行短期令牌的代理环境变量（`HTTPS_PROXY=http://exec_<token>@agent-gateway.internal:3128`）。`Agent Gateway` 开启 `tunnelProtocol: connect` 监听代理流量，无需解密第三方 HTTPS 载荷即可提取 `CONNECT` 握手头中的短期令牌与目标主机名（及透传 TLS SNI），通过 `networkExtAuthz` 回调 `Agent Manager` 的高速策略接口实时裁决，并在网关本地按“令牌 + 目标主机端口”做短周期缓存：

```yaml
binds:
- port: 3128
  tunnelProtocol: connect
  listeners:
  - name: sandbox-egress
    frontendPolicies:
      networkExtAuthz:
        target: agent-manager-policy.agent-system.svc:8080
        failureMode: deny
        protocol:
          http:
            path: '"/internal/v1/egress/check"'
            requestHeaders:
              content-type: '"application/json"'
            body: |
              json({
                "proxyAuth": string(source.connectHeaders["proxy-authorization"][0]).orValue(""),
                "authority": request.host,
                "port": destination.port
              })
        cache:
          key: 'string(source.connectHeaders["proxy-authorization"][0]).orValue("") + "|" + request.host + ":" + string(destination.port)'
          maxSize: 50000
          defaultExpiration: 30s
    routes:
    - name: dynamic-egress
      backends:
      - dynamic: {}
```

网关与策略接口在公网出口上强制执行四条安全基线：

1. 平台黑名单优先于个性化白名单：`Agent Manager` 裁决时最先匹配平台级 `deny.always` 全局封禁列表，任何 Agent 自定义白名单都无法覆盖全局红线。
2. 出站端口封顶：默认仅放行目标端口 `80` 与 `443`（特定代码托管场景可按需白名单开放 `22`），阻断非常规端口连接。
3. 按授权域名独立解析拨号：鉴权通过后，网关忽略客户端传入的目标 IP，自行对已授权域名发起 DNS 解析并建立上游连接，防止伪造 TLS SNI 绕过校验。
4. 封禁全量私网与元数据地址防 DNS Rebinding：生产环境强制配置 `AGENTGATEWAY_DYNAMIC_BACKEND_BLOCKED_CIDRS`，在网关默认拦截环回与链路本地地址的基础上，将 `10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`、`100.64.0.0/10`、`fc00::/7` 及云主机 `169.254.169.254` 元数据网段全部纳入黑名单，即使外部域名动态解析回企业内网 IP 也会在拨号前直接阻断。

## 五、记忆服务层：三阶段介入的 Agent Memory

为了让 Agent 跨会话沉淀用户偏好、项目背景与历史排障经验，同时守住多租户权限边界，沙箱容器不直连记忆存储，由独立的 `Agent Memory` 分三个阶段介入会话生命周期：

- 会话启动前：`Agent Manager` 根据当前用户身份与 Agent 场景预检索高相关度记忆片段，随首轮上下文一并装配下发。
- 会话运行中：Agent 需要主动检索更多背景或写入新知识时，统一通过 `Agent Gateway` 暴露的受控 Memory MCP 工具完成读写，沙箱本身不持有记忆库访问凭据。
- 会话结束后（Dream）：后台通过异步 `Dream` 机制定期扫描已结束的会话事件流，提炼、去重并整合有价值的经验回写长期记忆库，涉及敏感维度的条目经过隐私脱敏校验与人工确认后生效。

## 六、一次完整会话的端到端流转

![会话执行、事件上报与 SSE 断线续传时序](/assets/images/enterprise-ai-agent-platform-architecture/session-and-gateway-flow.png)

串起上述全部组件，一次对话请求从进入平台到执行收尾的完整链路如下：

1. 接入与沙箱分配：Web、CLI 和 SDK 调用 Manager 的会话接口，入站 A2A 请求由 Agent Gateway 转交 Manager。`Agent Manager` 完成权限校验、预拉取长期记忆、签发当次执行的短期网关令牌，并按 Agent 配置分配算力：常规任务通过 `SandboxClaim` 从 `ephemeral-warm` 预热池秒级认领空闲实例；需要跨周期保留数 GB 代码与产物的研发任务则直连或唤醒挂起在 `Suspended` 状态的 `stateful-dedicated` 专属沙箱，直接复用原 PVC 工作目录。
2. 沙箱循环与四合一网关治理：`Agentlet` 通过控制面长连接拿到会话配置与短期令牌后拉起对应 Runtime。整个推理与执行循环运行在沙箱内，沙箱不持有任何外部真实密钥，运行时对外部服务的访问统一经由 `Agent Gateway` 受控转发：调模型走 `llm` 路由完成容灾与缓存断点注入，调内部服务走 `mcp` 路由做权限裁剪与身份换票，委派其他子 Agent 走 `a2a` 路由透传受限身份，访问公网资源走 `CONNECT` 隧道校验该 Agent 的动态域名白名单。
3. 事件流回传与多轮续接：Agentlet 向 Manager 上报执行事件，Manager 将事件写入 Redis Streams，并通过 SSE 推给客户端。后续消息优先交给仍存活的原沙箱。若临时沙箱已销毁，Manager 为新沙箱装配已保存的对话与工具记录；未持久化的文件和进程状态不会恢复。
