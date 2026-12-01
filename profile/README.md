# browser-mobile-cluster

Aivira 云浏览器 / 云手机平台相关仓库。对外产品与内部基建都在这个组织下。

## 平台拓扑

```mermaid
flowchart TB
  subgraph Product["产品与控制面"]
    AIV["aivira<br/>云浏览器/云手机产品<br/>会话 API · Browser Agent · 控制台 · 官网"]
    ADM["aivira-admin<br/>内部运营后台<br/>健康 · 容量 · 开关 · 告警 · 审计"]
  end

  subgraph BrowserPlane["云浏览器平面"]
    ABC["aivira-browser-cluster<br/>Firecracker 会话基建<br/>Host Agent · Fleet · CDP Edge · MCP/Skill"]
    UBB["umbra-browser-build<br/>自有反指纹 Chromium<br/>补丁 · 门禁 · 发布产物"]
  end

  subgraph PhonePlane["云手机平面"]
    UP["umbra-phone<br/>云手机指纹/真机化镜像<br/>Redroid guest · phone-realism"]
    RAC["redroid-arm-cluster<br/>ARM 宿主机多实例编排<br/>开停 · ADB · 租约"]
  end

  AIV -->|"浏览器会话调度"| ABC
  AIV -->|"云手机实例调度"| RAC
  ADM -.->|"运维观测/操作"| AIV
  ADM -.->|"节点与容量"| ABC
  ADM -.->|"节点与容量"| RAC

  UBB -->|"Chrome guest 二进制/rootfs"| ABC
  UP -->|"安卓 guest 镜像"| RAC
```

## 仓库角色

| 仓库 | 角色 |
|---|---|
| [aivira](https://github.com/browser-mobile-cluster/aivira) | 对外产品与控制台：云浏览器/云手机会话 API、Browser Agent、官网 |
| [aivira-admin](https://github.com/browser-mobile-cluster/aivira-admin) | 内部运营后台：集群健康、容量、能力开关、告警与审计 |
| [aivira-browser-cluster](https://github.com/browser-mobile-cluster/aivira-browser-cluster) | 浏览器会话基建：Firecracker Host Agent / Fleet / CDP Edge，对外 MCP/Skill |
| [umbra-browser-build](https://github.com/browser-mobile-cluster/umbra-browser-build) | 自有反指纹 Chromium 构建与发布，供浏览器集群灌入 guest |
| [redroid-arm-cluster](https://github.com/browser-mobile-cluster/redroid-arm-cluster) | ARM 云手机宿主机编排：多实例开停、ADB、租约 |
| [umbra-phone](https://github.com/browser-mobile-cluster/umbra-phone) | 云手机指纹与真机化镜像，供 ARM 集群使用 |

## 分层一览

- **产品入口**：`aivira`
- **对内运营**：`aivira-admin`
- **浏览器侧**：`aivira-browser-cluster`（基建）+ `umbra-browser-build`（浏览器本体）
- **云手机侧**：`redroid-arm-cluster`（编排）+ `umbra-phone`（镜像本体）
