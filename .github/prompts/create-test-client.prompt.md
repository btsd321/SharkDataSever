---
description: "Generate a standalone MQTT test client that subscribes to downlink messages and publishes uplink messages for SharkDataServer development and testing."
argument-hint: "Specify which messages to subscribe/publish and any special test scenarios"
agent: "agent"
---

Generate a standalone Node.js MQTT test client for SharkDataServer.

## Requirements

- Connect to `mqtt://127.0.0.1:3333` using the `mqtt` package
- Use `protobufjs` to load [proto/messages.proto](../../proto/messages.proto)
- **Subscribe** to the specified downlink messages and pretty-print decoded payloads to console
- **Publish** sample uplink messages at their correct frequencies using `setInterval`
- All messages use QoS 1 and Protobuf binary encoding (no JSON)
- Handle connection errors and disconnection gracefully

## Code Pattern

Follow the style in [js/test-visual-mqtt-client.js](../../js/test-visual-mqtt-client.js).

```javascript
const mqtt = require('mqtt');
const protobuf = require('protobufjs');
const path = require('path');

async function main() {
    const root = await protobuf.load(path.join(__dirname, '../proto/messages.proto'));
    const client = mqtt.connect('mqtt://127.0.0.1:3333');

    client.on('connect', () => {
        // Subscribe to downlink messages
        client.subscribe('GameStatus', { qos: 1 });

        // Publish uplink messages
        const RemoteControl = root.lookupType('RemoteControl');
        setInterval(() => {
            const msg = RemoteControl.create({ mouse_x: 0, keyboard_value: 0 });
            client.publish('RemoteControl', RemoteControl.encode(msg).finish(), { qos: 1 });
        }, 1000 / 75); // 75Hz
    });

    client.on('message', (topic, payload) => {
        const MsgType = root.lookupType(topic);
        console.log(topic, MsgType.decode(payload).toJSON());
    });
}

main().catch(console.error);
```

## Context

- Full message reference: [docs/Protocol.md](../../docs/Protocol.md)
- Protobuf definitions: [proto/messages.proto](../../proto/messages.proto)
