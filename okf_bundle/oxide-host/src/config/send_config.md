---
okf_version: "0.2"
type: Function
title: send_config
resource: oxide-host/src/config.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/config/send_config
language: rust
---

# send_config

## Signature

```rust
impl ConfigManager { pub fn send_config(&self, _connection: &McuConnection) -> Result<(), ()> }
```

## Visibility

- `pub`

## Source
Lines 72–75 in `oxide-host/src/config.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [config](/oxide-host/src/config.md) |
