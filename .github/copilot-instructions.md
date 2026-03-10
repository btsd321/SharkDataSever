# SharkDataServer — Copilot 工作区指南

## 项目概述

SharkDataServer 是 RoboMaster 2026 赛事的模拟服务器，为自定义客户端开发提供：
- **MQTT 服务**：基于 Protobuf v3 的二进制消息协议，端口 `3333`
- **Web 可视化界面**：MQTT 调试工具，端口 `2026`
- **UDP 视频流**：HEVC (H.265) 格式视频分片传输，端口 `3334`

## 架构概览

```
js/mqtt-server-visual.js   ← 主服务：MQTT Broker + Web UI
js/UDPserver.js            ← UDP 视频流发送服务
proto/messages.proto       ← Protobuf v3 消息定义（权威来源）
docs/Protocol.md           ← 人类可读协议文档
```

**消息分类（Protocol.md / messages.proto 定义）：**
- `rm_client_up` package：上行消息（客户端 → 服务器），如 `RemoteControl`、`DartCommand`
- `rm_client_down` package（或无 package）：下行消息（服务器 → 客户端），如 `GameStatus`、`RobotDynamicStatus`

## 构建与运行

```bash
npm install                # 安装依赖
npm run mqtt-visual        # 启动 MQTT 可视化服务
npm run udp                # 启动 UDP 视频流服务
npm run proto              # 重新编译 Protobuf（生成 proto/messages.js 和 messages.d.ts）
```

## 核心约定

- **协议定义权威来源**：`proto/messages.proto`。新增或修改消息时，先改 `.proto` 文件，再运行 `npm run proto` 重新编译
- **Protobuf 序列化**：所有 MQTT 消息均使用 binary Protobuf 编码，**不使用 JSON**
- **Topic 命名**：MQTT Topic 名称与 Protobuf Message 名称完全一致（区分大小写）
- **QoS**：统一使用 QoS 1
- **UDP 包头**：固定 8 字节（uint16 帧编号 + uint16 分片序号 + uint32 总字节数，均为大端序）；负载最大 1024 字节
- **端口冲突**：`mqtt-server.js` 与 `mqtt-server-visual.js` 均使用端口 3333，不可同时运行

## 依赖说明

| 包 | 用途 |
|---|---|
| `aedes` | 轻量 MQTT Broker |
| `protobufjs` | Protobuf 运行时序列化/反序列化 |
| `mqtt` | MQTT 客户端（用于测试） |
| `fluent-ffmpeg` | 视频转码 |

## 参考文档

- 完整协议：[docs/Protocol.md](../docs/Protocol.md)
- Protobuf 定义：[proto/messages.proto](../proto/messages.proto)
- 脚本说明：[scripts/README.md](../scripts/README.md)
