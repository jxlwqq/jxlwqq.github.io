---
layout: post
title: "Kubernetes 流水线集群中的 Windows 容器实践"
date: 2023-06-17 20:46:59 +0800
categories: kubernetes windows containers ci-cd
---

* TOC
{:toc}

在企业生产环境中，往往仍有一批存量服务运行在 Windows 技术栈上（例如基于 `.NET Framework` 的应用）。传统做法是为它们单独维护物理机或虚拟机作为构建 Agent，环境漂移、扩缩容慢、运维体系割裂的问题都很明显。

把 Windows 节点纳入现有的 Kubernetes 流水线集群，可以让 Windows 构建任务也走统一的容器化编排、镜像版本管理与弹性调度。但这并不是简单加几个 Node 就能跑起来的——Windows 内核模型、容器网络（HNS / Calico）和资源隔离机制都与 Linux 存在本质差异。本文结合 Kubernetes 与 Calico 官方文档以及流水线集群的落地经验，系统梳理架构约束、Calico 网络改造、节点接入、调度隔离与排障要点。

## 一、整体架构与可行性

在 Kubernetes 中运行 Windows 容器，采用的是**异构混部架构**：

- **控制平面（Control Plane）**：仅支持 Linux 节点。
- **工作节点（Worker Nodes）**：Linux 节点与 Windows 节点并存。
- **CI/CD 引擎（以 Argo Workflows 为例）**：Argo Server 与 Workflow Controller 只能运行在 Linux 节点上，但 Workflow Executor 支持在 Windows 节点运行，因此可以在同一条流水线中按步骤自由编排 Linux 容器和 Windows 容器。

![Kubernetes Windows 容器架构](/assets/images/windows-containers-in-kubernetes-pipeline-cluster/windows-containers.jpg)

从生态成熟度来看，Kubernetes 对 Windows 节点的支持主要由微软团队持续推进。微软已将大量 Microsoft 365 服务迁移到 AKS 的 Windows Worker 节点上，AWS EKS、Azure AKS、Google GKE、阿里云 ACK 与华为云 CCE 也均已提供完整的 Windows 节点池支持。

## 二、Windows 容器与 Linux 容器的核心差异

在动手改造集群之前，有几个底层差异必须先摸清楚，否则上线后极易踩坑：

| 维度 | Linux 容器 | Windows 容器 | 工程影响 |
| --- | --- | --- | --- |
| **内核与 OS 版本兼容** | 共享宿主机内核，对发行版版本宽容 | Kubernetes 仅支持**进程隔离**，宿主机 OS 主次版本必须与基础镜像、`pause` 镜像严格匹配 | Windows Server 2019 节点只能跑 LTSC 2019 镜像，版本错配会直接启动失败 |
| **特权容器** | 支持 `privileged: true` | **不支持**传统特权容器，改用 **HostProcess Containers** | 节点级插件（如 CNI、监控 Agent）需通过 HostProcess 以宿主机原生进程运行 |
| **CPU 调度与隔离** | 支持 requests（CPU shares 下限保障）与 limits | 通过 Job Object 限制上限，**无法严格保证 CPU 下限** | 高负载混部时更容易出现 CPU 争抢 |
| **内存与 OOM 行为** | 支持内存超售，耗尽时由内核 OOM Killer 终止进程 | **没有原生 OOM Killer**，所有用户态内存视为虚拟内存，耗尽时会频繁写 Pagefile | 内存吃满不会立刻 OOMKill，而是触发剧烈磁盘换页拖垮整台节点 |
| **Kubelet 资源预留** | `--kube-reserved` / `--system-reserved` 可配合 cgroups 强隔离 | 仅从 `NodeAllocatable` 扣减可调度额度，不做硬隔离；驱逐能力受限 | 必须为 Windows OS、containerd、kubelet 留足余量（建议至少预留 2 GiB 内存） |
| **单 Pod 混部** | 仅 Linux 容器 | 仅 Windows 容器 | **单个 Pod 不能同时包含 Linux 与 Windows 容器** |

此外，在迁移存量 `.NET Framework` 构建任务时，还需要注意操作系统与 `.NET Framework` 版本的绑定关系。例如原有物理机构建环境可能是 `Windows Server 2016 + .NET Framework 4.7`，而容器化后切换为 `Windows Server 2019 + .NET Framework 4.7.2`；虽然小版本升级理论上向后兼容，但仍建议针对典型业务项目做完整的编译与产物回归验证。

## 三、Calico 网络改造与节点接入

在混部集群中，网络是最容易出问题的一环。Windows 节点底层依赖 **HNS（Host Network Service）** 管理容器网络，对 CNI 的封装模式和 IPAM 策略有明确限制。

### 3.1 集群侧 Calico 配置调整

如果现有 Linux 集群使用 Calico，接入 Windows 节点前必须满足以下条件：

1. **统一使用 VXLAN 封装**：Windows 不支持 Calico 的 IPIP 模式，且单集群内 Windows 节点只支持单一 IP 池封装类型，因此需要关闭 IPIP 和 BGP，统一走 VXLAN。
2. **放行 VXLAN 端口**：确保 Linux 与 Windows 节点之间的防火墙和安全组全部放行 **UDP 4789** 端口。
3. **开启 `strictAffinity: true`**：这是 Calico 官方文档中反复强调的硬性要求。如果不开启严格亲和性，Linux 节点在 IP 紧张时会自动借用分配给 Windows 节点的 IPAM 地址块，导致 Windows Pod 跨节点路由异常或无法分配 IP。

如果使用 `calicoctl` 与 `kubectl` 调整现有集群配置：

```bash
# 1. 开启 IPAM 严格亲和性，禁止 Linux 节点借用 Windows 节点的 IP 块
kubectl patch ipamconfigurations default --type merge --patch='{"spec": {"strictAffinity": true}}'

# 2. 关闭 IPIP 模式
calicoctl patch felixconfiguration default -p '{"spec":{"ipipEnabled":false}}'

# 3. 通过 Tigera Operator 禁用 BGP（若使用 Operator 管理 Calico）
kubectl patch installation default --type=merge -p '{"spec": {"calicoNetwork": {"bgp": "Disabled"}}}'
```

如果直接维护 Tigera Operator 的 `Installation` CR，对应配置如下：

```yaml
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  calicoNetwork:
    bgp: Disabled
    ipPools:
      - blockSize: 26
        cidr: 10.244.0.0/16
        encapsulation: VXLAN
        natOutgoing: Enabled
        nodeSelector: all()
```

### 3.2 Windows 节点前置要求

- **操作系统**：Windows Server 2019（1809）或 Windows Server 2022，并开启 Windows `Containers` 功能。
- **容器运行时**：推荐 **containerd**（v1.6+），避免使用已移除支持的 dockershim。
- **远程管理与协议**：启用 WinRM 或 RDP 便于排障，并开启 TLS 1.2。

### 3.3 节点组件安装方式

Calico 官方提供两种 Windows 节点部署模式：

- **HostProcess 容器模式（K8s v1.22+ 推荐）**：由 Tigera Operator 通过 HostProcess DaemonSet 直接在 Windows 节点拉起 `calico-node-windows`，与 Linux 节点保持一致的声明式运维体验。
- **原生 Windows Service 脚本模式**：将 `containerd`、`CalicoNode`、`CalicoFelix`、`kubelet`、`kube-proxy` 作为宿主机服务安装运行，适合离线/自建集群精细控制。

以原生脚本安装为例，在 Windows 节点以管理员身份执行 PowerShell：

```powershell
# 1. 启动 WinRM 服务并启用 TLS 1.2
Enable-PSRemoting -Force
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

# 2. 安装 containerd 并配置 CNI 目录
Invoke-WebRequest https://docs.tigera.io/calico/3.26/scripts/Install-Containerd.ps1 -OutFile c:\Install-Containerd.ps1
c:\Install-Containerd.ps1 -ContainerDVersion 1.7.2 -CNIConfigPath "c:/etc/cni/net.d" -CNIBinPath "c:/opt/cni/bin"

# 3. 将集群 kubeconfig 放置到 c:\k\config
mkdir c:\k
New-Item c:\k\config -ItemType File
notepad.exe c:\k\config

# 4. 安装 Calico for Windows（版本需与集群侧保持一致）
Invoke-WebRequest https://github.com/projectcalico/calico/releases/download/v3.26.0/install-calico-windows.ps1 -OutFile c:\install-calico-windows.ps1
$env:CNI_BIN_DIR = "c:/opt/cni/bin"
$env:CNI_CONF_DIR = "c:/etc/cni/net.d"
c:\install-calico-windows.ps1 -KubeVersion 1.27.3

# 5. 安装并启动 kubelet 与 kube-proxy 服务
C:\CalicoWindows\kubernetes\install-kube-services.ps1
Start-Service -Name kubelet
Start-Service -Name kube-proxy

# 6. 验证全部核心服务处于 Running 状态
Get-Service -Name WinRM, containerd, CalicoNode, CalicoFelix, kubelet, kube-proxy
```

## 四、基础镜像选型与调度隔离

### 4.1 Windows 基础镜像选型

微软官方提供四类 Windows 容器基础镜像，磁盘体积与 API 完整度差异很大：

| 基础镜像 | 体积量级 | 特点与适用场景 |
| --- | --- | --- |
| **Nano Server** | 超轻量（几百 MB） | 仅支持现代 `.NET`（.NET Core / .NET 6+）等新应用，不支持传统 `.NET Framework` |
| **Server Core** | 中等（数 GB） | 支持传统 `.NET Framework` 与绝大多数 Windows Server API，**CI 构建镜像首选** |
| **Windows** | 较大 | 包含更完整的 Windows GUI/媒体等系统 API |
| **Windows Server** | 最大 | 接近完整 Windows Server 功能集，体积开销最大 |

在流水线构建场景下，构建工具链（Git、Node.js、VS Build Tools、JFrog CLI 等）通常基于 `mcr.microsoft.com/windows/servercore:ltsc2019`（或 `ltsc2022`）分层制作，避免每次构建拉取过大的自定义镜像。同时，由于 Windows 镜像普遍是 Linux 镜像的十倍以上，**Windows 节点必须配备充足的磁盘空间用于本地镜像缓存**。

### 4.2 生产级调度隔离策略

在 Linux/Windows 混部集群中，**绝对不要只靠一个 `nodeSelector`**。原因很简单：存量 Linux 工作负载通常没有写 `kubernetes.io/os: linux`，一旦集群加入 Windows 节点，默认调度器完全可能把 Linux Pod 调度到 Windows 节点上导致启动失败。

生产环境的标准隔离组合是「**节点污点 + `spec.os.name` + 节点选择器 + 容忍度**」：

1. **给 Windows 节点打污点**：

```bash
kubectl taint nodes <windows-node-name> os=windows:NoSchedule
```

2. **在 Pod 模板中显式声明 OS、选择器与容忍度**：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dotnet-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: dotnet-app
  template:
    metadata:
      labels:
        app: dotnet-app
    spec:
      os:
        name: windows # K8s 1.25+ 稳定特性，kubelet 会强校验节点 OS 是否匹配
      nodeSelector:
        kubernetes.io/os: windows
        # 若集群混部了 Server 2019 与 2022，需按 build 号精确锁定
        node.kubernetes.io/windows-build: "10.0.17763"
      tolerations:
        - key: "os"
          operator: "Equal"
          value: "windows"
          effect: "NoSchedule"
      containers:
        - name: dotnet-app
          image: mcr.microsoft.com/dotnet/samples:dotnetapp
          ports:
            - containerPort: 80
              name: http
```

如果集群中同时存在多个 Windows Server 版本（如 2019 与 2022），还可以用 `RuntimeClass` 把 `nodeSelector`（含 `node.kubernetes.io/windows-build`）和 `tolerations` 打包封装起来，业务侧只需在 Pod 上指定 `runtimeClassName: windows-2019`，就能避免重复填写调度规则。

### 4.3 Argo Workflows 混合流水线示例

虽然单个 Pod 不能同时包含 Linux 和 Windows 容器，但在 Argo Workflows 中，一条流水线的不同步骤完全可以跨 OS 协作——例如在 Windows 节点完成 `.NET` 编译打包，再交由 Linux 节点做制品上传或后续发布动作：

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: hybrid-windows-build-
spec:
  entrypoint: ci-pipeline
  templates:
    - name: ci-pipeline
      steps:
        - - name: build-on-windows
            template: windows-build
        - - name: notify-on-linux
            template: linux-post-step

    - name: windows-build
      nodeSelector:
        kubernetes.io/os: windows
      tolerations:
        - key: "os"
          operator: "Equal"
          value: "windows"
          effect: "NoSchedule"
      container:
        image: mcr.microsoft.com/windows/servercore:ltsc2019
        command: ["cmd", "/c"]
        args: ["echo Building .NET project on Windows container..."]

    - name: linux-post-step
      nodeSelector:
        kubernetes.io/os: linux
      container:
        image: alpine:3.19
        command: ["sh", "-c"]
        args: ["echo Post-build step running on Linux node."]
```

## 五、存储、资源规划与降级兜底

- **存储**：流水线工作目录可优先使用 Local 存储，配置方式与 Linux 节点类似；需要注意 Windows 容器内路径分隔符（`\`）以及卷挂载不支持部分 Linux 特有的 `subPath` / 文件权限位语义。
- **资源预留**：由于 Windows 缺乏 OOM Killer 且系统服务开销较高，建议每个 Windows 节点至少为宿主机进程预留 **2 GiB 以上内存**，结合节点规格与构建并发度合理限制单节点最大 Pod 密度，防止触发严重 Pagefile 换页。
- **降级方案**：如果在推广期遇到 Windows Server 节点资源不足，或个别老旧 `.NET` 项目存在容器化兼容性问题，可以在流水线中保留降级通道——通过 HTTP/RPC 接口触发传统物理机/虚拟机构建节点执行编译，构建完成后再将产物归档上传至 Artifactory，做到对上层研发流程透明切换。

## 六、高频故障排查速查

### 1. 节点侧组件状态与日志检查

原生服务模式下，先检查核心服务是否全部处于 `Running`：

```powershell
Get-Service -Name kubelet, kube-proxy, containerd, CalicoFelix, CalicoNode
```

如果是 HostProcess Operator 模式，可以直接通过 `kubectl` 查看 Windows Calico Pod 日志：

```bash
kubectl logs -n calico-system -l k8s-app=calico-node-windows
```

### 2. Pod 长期停滞在 `ContainerCreating`

常见原因有两类：
- **Pause（Sandbox）镜像拉取超时或版本不对**：Windows 容器创建沙箱时依赖匹配版本的 `pause` 镜像，建议提前在节点手动预拉取：

```powershell
& "C:\Program Files\containerd\ctr.exe" -n k8s.io image pull registry.k8s.io/pause:3.8
```

- **HNS / VXLAN 网络初始化失败**：若 Calico 日志出现 `Unable to create hns network` 或 `Could not find vxlan0`，优先检查节点间 **UDP 4789** 端口是否放行、containerd 的 CNI 目录配置是否与 Calico 一致。

### 3. 容器启动后反复重启（CrashLoopBackOff）

检查 containerd 配置文件（`config.toml`）中的 `sandbox_image` 是否与当前 Windows Server 主机版本兼容。Kubernetes 要求容器镜像、pause 镜像与宿主机 OS 版本号保持一致。

### 4. Pod 报 `ErrImagePull` 或 `ImagePullBackOff`

除常规镜像仓库鉴权与网络问题外，在 Windows 节点上最常见的原因是**镜像 manifest 不包含当前宿主机对应的 OS Build 版本**。确认 `nodeSelector`（特别是 `node.kubernetes.io/windows-build`）是否将 Pod 调度到了正确版本的节点。

### 5. Linux Pod 正常但 Windows Pod 跨节点不通

优先排查 Calico IPAM 的 `strictAffinity` 是否已设为 `true`，并通过 `calicoctl ipam show --show-blocks` 确认 Windows 节点拥有独立的 IPAM block 归属。

## 七、参考资料

- [Windows in Kubernetes — Kubernetes 官方文档](https://kubernetes.io/docs/concepts/windows/)
- [Guide for scheduling Windows containers in Kubernetes](https://kubernetes.io/docs/concepts/windows/user-guide/)
- [Install Calico for Windows on Kubernetes — Tigera 官方文档](https://docs.tigera.io/calico/latest/getting-started/kubernetes/windows-calico/kubernetes/)
- [Troubleshoot Calico for Windows](https://docs.tigera.io/calico/latest/getting-started/kubernetes/windows-calico/troubleshoot)
- [Argo Workflows — Windows Container Support](https://argo-workflows.readthedocs.io/en/latest/windows-support/)
- [Windows Container Base Images & Version Compatibility — Microsoft Learn](https://learn.microsoft.com/en-us/virtualization/windowscontainers/deploy-containers/version-compatibility)
