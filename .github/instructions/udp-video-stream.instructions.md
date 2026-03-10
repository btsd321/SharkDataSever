---
description: "Use when working on UDP video streaming, packet framing, HEVC frame fragmentation, or implementing a UDP receiver/client. Covers the 8-byte header format, chunk reassembly, and video source management."
applyTo: js/UDPserver.js, js/udp-video-streamer.js
---

# UDP 视频流开发规范

## 包结构

每个 UDP 包由 **8 字节包头** + **视频数据（最多 1024 字节）** 组成：

```
┌──────────┬──────────┬────────────┬──────────────────────────┐
│ 帧编号    │ 分片序号  │ 总字节数    │ HEVC 视频数据             │
│ uint16 BE│ uint16 BE│ uint32 BE  │ 最大 1024 字节            │
│ offset 0 │ offset 2 │ offset 4   │ offset 8                  │
└──────────┴──────────┴────────────┴──────────────────────────┘
```

## 包头字段定义

| 字段 | 类型 | 偏移 | 字节数 | 说明 |
|------|------|------|--------|------|
| 帧编号 | `uint16` 大端序 | 0 | 2 | 0–65535 循环递增 |
| 分片序号 | `uint16` 大端序 | 2 | 2 | 帧内分片索引，从 0 开始 |
| 总字节数 | `uint32` 大端序 | 4 | 4 | 该帧 HEVC 数据的完整字节数 |

## 分片策略

- 单帧视频数据超过 **1024 字节**时拆分为多个 UDP 包
- 最后一个分片可能小于 1024 字节
- 接收端按 `(帧编号, 分片序号)` 重组，当 `receivedBytes === totalBytes` 时认为帧完整

## 接收端重组示例

```javascript
const dgram = require('dgram');
const socket = dgram.createSocket('udp4');
const frameBuffer = new Map();

socket.on('message', (msg) => {
    const frameId    = msg.readUInt16BE(0);
    const chunkIndex = msg.readUInt16BE(2);
    const totalBytes = msg.readUInt32BE(4);
    const videoData  = msg.subarray(8);

    if (!frameBuffer.has(frameId)) {
        frameBuffer.set(frameId, { chunks: [], received: 0, total: totalBytes });
    }
    const frame = frameBuffer.get(frameId);
    frame.chunks[chunkIndex] = videoData;
    frame.received += videoData.length;

    if (frame.received === frame.total) {
        const complete = Buffer.concat(frame.chunks);
        // 处理完整 HEVC 帧...
        frameBuffer.delete(frameId);
    }
});

socket.bind(3334, '127.0.0.1');
```

## 视频源管理

- 视频文件存放于 `VideoSource/` 目录
- 支持主流格式，服务会自动调用 `fluent-ffmpeg` 转码为 HEVC
- 默认发送端口：`3334`，目标地址：`127.0.0.1`

## 开发约定

- 包头字段均使用**大端序（Big Endian）**
- 帧编号溢出后从 0 重新开始（uint16 自然溢出）
- 不要同时运行两个 UDP 服务实例（端口冲突）
- `UDPserver.js` 是主服务；`udp-video-streamer.js` 是备用版本
