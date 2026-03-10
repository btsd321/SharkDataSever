---
description: "Add a new uplink (client-to-server) MQTT message to SharkDataServer. Handles Protobuf definition and server-side receive handler."
argument-hint: "Describe the new message: name, purpose, fields, and frequency"
agent: "agent"
---

Add a new **uplink (client → server)** MQTT message to SharkDataServer.

## Steps

1. **Define the Protobuf message** in [proto/messages.proto](../../proto/messages.proto):
   - Add the new `message` block inside the `rm_client_up` package section
   - Follow existing field naming conventions (snake_case)
   - Include a comment with purpose and frequency

2. **Recompile Protobuf** by running:
   ```
   npm run proto
   ```

3. **Register the message** in [js/mqtt-server-visual.js](../../js/mqtt-server-visual.js):
   - Add the message name to the `clientMessageNames` array
   - In the `aedes.on('publish', ...)` handler, add a case to decode and log the new message

4. **Verify receipt** by using the Web UI at http://127.0.0.1:2026 to send a test payload.

## Context

- All uplink messages use QoS 1 and Protobuf binary encoding
- Topic name equals the Message name exactly
- See [docs/Protocol.md](../../docs/Protocol.md) for existing uplink message patterns
