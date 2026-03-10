---
description: "Use when adding, modifying, or debugging MQTT messages, Protobuf definitions, or topic handling. Covers protocol conventions, message structure, serialization patterns, and the client/server message classification."
applyTo: proto/**, js/mqtt-server*.js, js/test-visual-mqtt-client.js
---

# MQTT 协议开发规范

## 消息分类

### 上行消息（Client → Server）
- Protobuf package: `rm_client_up`
- 客户端 Publish，服务器接收
- 定义于 [proto/messages.proto](../../proto/messages.proto) 的 `rm_client_up` package

### 下行消息（Server → Client）
- Protobuf package: `rm_client_down`（或无 package）
- 服务器 Publish，客户端 Subscribe
- 定义于 [proto/messages.proto](../../proto/messages.proto) 的 `rm_client_down` package

## 消息发送频率

| 频率 | 消息类型 |
|------|---------|
| 75Hz | `RemoteControl` |
| 10Hz | `RobotDynamicStatus` |
| 5Hz  | `GameStatus` |
| 1Hz  | 大部分状态同步消息 |
| 触发式 | `Event`、`MapClickInfoNotify`、`PenaltyInfo` |

## 开发约定

- **Topic 与 Message 同名**：MQTT Topic 必须与 Protobuf Message 名称完全一致，区分大小写
- **仅使用 Protobuf 二进制编码**：禁止将消息序列化为 JSON
- **QoS 统一为 1**：所有消息使用 QoS 1（至少一次送达）
- **新增消息流程**：
  1. 在 `proto/messages.proto` 中添加 message 定义
  2. 运行 `npm run proto` 重新编译
  3. 在 `js/mqtt-server-visual.js` 的 `serverMessageNames` 或 `clientMessageNames` 数组中注册

## Protobuf 序列化示例

```javascript
const protobuf = require('protobufjs');

// 加载
const root = await protobuf.load('proto/messages.proto');
const GameStatus = root.lookupType('GameStatus');

// 编码（服务器发送）
const msg = GameStatus.create({ current_stage: 4, stage_countdown_sec: 300 });
const buffer = GameStatus.encode(msg).finish();
client.publish('GameStatus', buffer, { qos: 1 });

// 解码（客户端接收）
const decoded = GameStatus.decode(payload);
```

## 字段类型约束

| Protobuf 类型 | JavaScript 值 | 范围/说明 |
|--------------|--------------|---------|
| `int32` | `number` | -2,147,483,648 ~ 2,147,483,647 |
| `uint32` | `number` | 0 ~ 4,294,967,295 |
| `uint64` | `Long` 或 `string` | 使用 protobufjs Long 类型 |
| `float` | `number` | 单精度浮点 |
| `bool` | `boolean` | `true` / `false` |
| `bytes` | `Buffer` | 上行 `data` 字段最大 30 字节 |
| `string` | `string` | UTF-8 编码 |
| `repeated T` | `T[]` | 数组字段 |

## 完整消息列表

参见 [docs/Protocol.md](../../docs/Protocol.md)。
