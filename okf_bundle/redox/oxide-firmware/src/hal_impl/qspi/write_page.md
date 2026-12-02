---
okf_version: "0.2"
type: Function
title: write_page
resource: redox/oxide-firmware/src/hal_impl/qspi.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/hal_impl/qspi/write_page
language: rust
---

# write_page

## Signature

```rust
impl QspiDriver<'d> { fn write_page(&mut self, addr: u32, data: &[u8]) -> Result<(), Self::Error> }
```

## Type Parameters

- `'d`

## Source
Lines 72–84 in `redox/oxide-firmware/src/hal_impl/qspi.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [qspi](/redox/oxide-firmware/src/hal_impl/qspi.md) |
