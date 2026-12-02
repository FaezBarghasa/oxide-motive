---
okf_version: "0.2"
type: Function
title: save_to_mcu
resource: oxide-host/src/config.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/config/save_to_mcu
language: rust
---

# save_to_mcu

## Signature

```rust
impl TableEditor { pub fn save_to_mcu(&self, connection: &mut McuConnection) -> Result<(), ()> }
```

## Visibility

- `pub`

## Source
Lines 33–47 in `oxide-host/src/config.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [config](/oxide-host/src/config.md) |
