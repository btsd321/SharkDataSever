---
description: "Add a new downlink (server-to-client) MQTT message to SharkDataServer. Handles Protobuf definition, server registration, and auto-publish setup."
argument-hint: "Describe the new message: name, purpose, fields, and frequency"
agent: "agent"
---

Add a new **downlink (server → client)** MQTT message to SharkDataServer.

## Steps

1. **Define the Protobuf message** in [proto/messages.proto](../../proto/messages.proto):
   - Add the new `message` block inside the `rm_client_down` package section
   - Follow existing field naming conventions (snake_case)
   - Include a comment with purpose and frequency

2. **Recompile Protobuf** by running:
   ```
   npm run proto
   ```

3. **Register the message** in [js/mqtt-server-visual.js](../../js/mqtt-server-visual.js):
   - Add the message name to the `serverMessageNames` array
   - Add a default config entry in `downlinkConfigs` with `frequency` and sample field values

4. **Add status mappings** (if the message has enum-like `uint32` fields):
   - Add the field's value-label mapping to `this.statusMappings` in the constructor

## Context

- Message name must exactly match the MQTT Topic name
- All messages use QoS 1, Protobuf binary encoding
- See [docs/Protocol.md](../../docs/Protocol.md) for existing message patterns
- The new message will automatically appear in the Web UI at http://127.0.0.1:2026
