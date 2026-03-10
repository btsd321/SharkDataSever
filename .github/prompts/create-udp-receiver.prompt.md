---
description: "Generate a standalone UDP receive client that reassembles HEVC video frames from SharkDataServer's fragmented UDP stream."
argument-hint: "Describe any special handling needed, e.g., save to file, pipe to decoder, display frame stats"
agent: "agent"
---

Generate a Node.js UDP client that receives and reassembles the HEVC video stream from SharkDataServer.

## Requirements

- Bind to `127.0.0.1:3334` using Node.js `dgram` module
- Parse the **8-byte packet header**:
  - `readUInt16BE(0)` → frame ID
  - `readUInt16BE(2)` → chunk index
  - `readUInt32BE(4)` → total bytes for this frame
- Reassemble chunks using a `Map<frameId, { chunks, received, total }>`
- When `received === total`, the frame is complete — handle it as specified

## Code Pattern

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
        const completeFrame = Buffer.concat(frame.chunks);
        // TODO: handle complete HEVC frame
        console.log(`Frame ${frameId}: ${completeFrame.length} bytes`);
        frameBuffer.delete(frameId);
    }
});

socket.bind(3334, '127.0.0.1', () => console.log('Listening on udp://127.0.0.1:3334'));
```

## Context

- Server implementation: [js/UDPserver.js](../../js/UDPserver.js)
- Video format: HEVC (H.265) raw stream
- Max payload per packet: 1024 bytes; header is always 8 bytes (Big Endian)
