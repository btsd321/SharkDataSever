---
description: "Use when writing or editing any JavaScript file in this project. Covers Node.js coding conventions, module patterns, error handling, and project-specific style rules."
applyTo: js/**/*.js
---

# Node.js 编码规范

## 模块与依赖

- 使用 CommonJS 模块（`require` / `module.exports`），不使用 ES Module（`import/export`）
- 依赖通过 `npm install` 管理，不要内联第三方代码

## 代码风格

- 缩进：4 个空格
- 字符串：优先使用单引号 `'`
- 类定义：使用 ES6 `class` 语法
- 回调 vs Promise：新代码优先使用 `async/await`；与 aedes/mqtt 回调 API 交互时保留回调风格

## 关键依赖用法

### aedes（MQTT Broker）
```javascript
const aedes = require('aedes')();
const server = net.createServer(aedes.handle);
server.listen(3333, '127.0.0.1');
```

### protobufjs（消息序列化）
```javascript
const protobuf = require('protobufjs');
const root = await protobuf.load(path.join(__dirname, '../proto/messages.proto'));
const MsgType = root.lookupType('MsgType');
const buf = MsgType.encode(MsgType.create({ field: value })).finish();
```

### mqtt（测试客户端）
```javascript
const mqtt = require('mqtt');
const client = mqtt.connect('mqtt://127.0.0.1:3333');
client.on('connect', () => { /* ... */ });
client.on('message', (topic, payload) => { /* ... */ });
```

## 端口配置

| 服务 | 端口 | 说明 |
|------|------|------|
| MQTT Broker | `3333` | `mqtt-server-visual.js` 和 `mqtt-server.js` 不可同时运行 |
| Web UI | `2026` | 仅 `mqtt-server-visual.js` 使用 |
| UDP 视频流 | `3334` | `UDPserver.js` |

## 错误处理

- TCP/UDP 服务器绑定失败时输出明确错误信息并退出进程
- Protobuf 解码失败时捕获异常并记录日志，**不允许崩溃整个服务**
- 文件读取（视频、proto 文件）失败时打印路径信息辅助调试
