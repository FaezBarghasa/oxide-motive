---
okf_version: "0.2"
type: Function
title: send_packet
resource: mqtt-async-embedded/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:mqtt-async-embedded"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: mqtt-async-embedded/src/lib/send_packet
language: rust
---

# send_packet

## Signature

```rust
impl MqttClient<'a, R, W> { fn send_packet(&mut self, packet: &[u8]) -> Result<(), MqttError> }
```

## Type Parameters

- `'a`
- `R`
- `W`

## Source
Lines 123–127 in `mqtt-async-embedded/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/mqtt-async-embedded/src/lib.md) |
