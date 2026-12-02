---
okf_version: "0.2"
type: Function
title: new
resource: mqtt-async-embedded/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:mqtt-async-embedded"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: mqtt-async-embedded/src/lib/new
language: rust
---

# new

## Signature

```rust
impl MqttClient<'a, R, W> { pub fn new(reader: R, writer: W, will: Option<Will<'a>>) -> Self }
```

## Type Parameters

- `'a`
- `R`
- `W`

## Visibility

- `pub`

## Source
Lines 65–73 in `mqtt-async-embedded/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/mqtt-async-embedded/src/lib.md) |
