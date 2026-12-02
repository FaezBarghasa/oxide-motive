---
okf_version: "0.2"
type: Function
title: send_publish
resource: mqtt-async-embedded/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:mqtt-async-embedded"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: mqtt-async-embedded/src/lib/send_publish
language: rust
---

# send_publish

## Signature

```rust
impl MqttClient<'a, R, W> { fn send_publish(&mut self, topic: &str, payload: &[u8], qos: QoS, packet_id: u16) -> Result<(), MqttError> }
```

## Type Parameters

- `'a`
- `R`
- `W`

## Source
Lines 149–180 in `mqtt-async-embedded/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/mqtt-async-embedded/src/lib.md) |
