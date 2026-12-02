---
okf_version: "0.2"
type: Function
title: erase_sector
resource: oxide-firmware/src/hal_impl/qspi.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/hal_impl/qspi/erase_sector
language: rust
---

# erase_sector

## Signature

```rust
impl QspiFlash { fn erase_sector(&mut self, sector: u32) -> Result<(), ()> }
```

## Source
Lines 47–50 in `oxide-firmware/src/hal_impl/qspi.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [qspi](/oxide-firmware/src/hal_impl/qspi.md) |
