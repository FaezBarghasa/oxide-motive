---
okf_version: "0.2"
type: Function
title: verify_firmware
resource: oxide-host/src/ota.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/ota/verify_firmware
language: rust
---

# verify_firmware

## Signature

```rust
impl OtaManager { pub fn verify_firmware(&self, firmware: &[u8], signature: &Signature) -> bool }
```

## Visibility

- `pub`

## Source
Lines 13–15 in `oxide-host/src/ota.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [ota](/oxide-host/src/ota.md) |
