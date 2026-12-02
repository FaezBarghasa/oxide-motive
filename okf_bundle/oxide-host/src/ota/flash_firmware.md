---
okf_version: "0.2"
type: Function
title: flash_firmware
resource: oxide-host/src/ota.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/ota/flash_firmware
language: rust
---

# flash_firmware

## Signature

```rust
impl OtaManager { pub fn flash_firmware(&self, _firmware: &[u8]) -> Result<(), ()> }
```

## Visibility

- `pub`

## Source
Lines 17–21 in `oxide-host/src/ota.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [ota](/oxide-host/src/ota.md) |
