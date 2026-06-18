<p align="center">
  <img src="assets/organization-logo.png" alt="EnerLink Logo" width="120">
</p>

# EnerLink

EnerLink 是面向新能源、电力自动化、工业物联网场景的工业协议接入能力平台，目标是把协议接入、点表管理、报文解析、诊断回放和 SDK 集成做成可复用的工程能力。

它不是大而全的 SCADA、EMS 平台或低代码组态工具，而是更靠近工程现场的协议能力层：帮助开发者、集成商和设备厂商更快接入 IEC104、Modbus、MQTT 等工业协议，并把这些能力复用到调试工具、SDK、网关和企业私有化场景中。

![EnerLink 组织宣传图](assets/organization-poster.png)

## 项目目标

- 用一套 Core 复用协议解析、会话管理、点表映射和诊断能力。
- 用 Studio 提供协议调试、报文查看、点表管理和示例体验。
- 用 SDK 支撑 C、C#、Go、Python、Java 等语言集成。
- 用 Gateway 支撑边缘侧协议采集、转换和转发。
- 用 Enterprise 支撑企业授权、商业插件、离线部署和私有化交付。

## 核心功能

- 协议调试：面向 IEC104、Modbus、MQTT 等协议的连接、收发、解析和诊断。
- 点表管理：支持工程点表、地址映射、数据类型、字节序和质量位等建模。
- 报文分析：记录原始报文、解析后报文、Session 状态和错误上下文。
- 诊断回放：面向现场排障沉淀可导出、可回放、可复盘的证据链。
- SDK 集成：为业务系统、网关、EMS、SCADA 或工业平台提供协议接入能力。
- Gateway 能力：面向边缘部署的协议采集、转换、路由和转发。

## 技术栈

| 模块 | 技术方向 |
| --- | --- |
| Core | Rust、异步运行时、协议编解码、统一事件与诊断模型 |
| Studio | Tauri、React、TypeScript、桌面客户端 |
| SDK | C ABI / FFI，面向 C、C#、Go、Python、Java 的语言封装 |
| Gateway | Rust，面向 Windows、Linux、ARM 等边缘部署环境 |
| 可视化与工具 | TanStack Table、ECharts、Monaco Editor、React Query 等 |

## 产品矩阵

```text
EnerLink
├── EnerLink Studio      协议调试工具 / Demo / 引流入口
├── EnerLink Core        统一协议能力核心
├── EnerLink SDK         多语言集成能力，核心商业产品
├── EnerLink Gateway     协议采集、转换、边缘网关
└── EnerLink Enterprise  企业授权、插件、私有化能力
```

## 开源边界

公开仓库主要用于开发者触达、基础能力演示、示例工程和公开文档。

可公开内容包括：

- Studio 壳子和基础调试能力。
- TCP、UDP、Serial 基础通信能力。
- MQTT 基础调试和示例。
- 示例工程、示例点表和基础配置模板。
- 用户文档、安装说明、快速开始和公开技术文章。

不公开内容包括：

- SDK 专有源码。
- 商业授权系统。
- 高级协议插件。
- Gateway 商业版实现。
- Enterprise 企业插件和私有化能力。
- 内部商业规划、授权策略、开发任务清单和未公开路线图。

## 商业化方向

EnerLink 采用“公开基础能力 + 商业授权能力”的产品策略。

- Studio 免费版：用于协议调试、Demo 展示和开发者试用。
- Studio 专业版：提供高级诊断、报告导出、批量点表和效率工具。
- SDK 授权：面向 EMS、SCADA、工业互联网平台、数据网关和自动化集成商。
- Gateway 授权：面向边缘侧协议采集、转换和转发场景。
- Enterprise 授权：面向企业私有化、离线授权、商业插件和定制集成。
- 技术支持：提供集成支持、协议适配、现场问题定位和年度维护服务。

典型客户包括储能 EMS 厂商、光伏监控平台、工业互联网平台、SCADA 厂商、数据网关厂商和自动化集成商。

## 文档入口

- [公开产品概览](docs/01_public_overview.md)
- [开源边界](docs/02_open_source_boundary.md)
- [GitHub 与 Git 操作说明](docs/03_git_github_workflow.md)
- [联系方式](docs/04_contact.md)

## 仓库说明

本仓库是 EnerLink 的公开文档仓库，不包含内部商业规划、授权实现细节、私有路线图、专有 SDK 源码、企业插件或未公开协议实现。


## 联系方式

作者：Glenn Liu（刘国田）

电话：+86 18322653727

邮箱：glennliu0607@gmail.com

微信：

![微信二维码](assets/WeChatQRCode.jpg)

## 许可证

本仓库采用 MIT License。

Copyright (c) 2026 Glenn Liu（刘国田）.
