---
okf_version: "0.2"
type: Function
title: erase_sector
resource: redox/oxide-firmware/src/hal_impl/qspi.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/hal_impl/qspi/erase_sector
language: rust
---

# erase_sector

## Signature

```rust
impl QspiDriver<'d> { fn erase_sector(&mut self, addr: u32) -> Result<(), Self::Error> }
```

## Type Parameters

- `'d`

## Source
Lines 86–97 in `redox/oxide-firmware/src/hal_impl/qspi.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [qspi](/redox/oxide-firmware/src/hal_impl/qspi.md) |
