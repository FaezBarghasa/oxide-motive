---
okf_version: "0.2"
type: Function
title: read_device_id
resource: redox/oxide-firmware/src/hal_impl/qspi.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/hal_impl/qspi/read_device_id
language: rust
---

# read_device_id

## Signature

```rust
impl QspiDriver<'d> { fn read_device_id(&mut self) -> Result<u32, Self::Error> }
```

## Type Parameters

- `'d`

## Source
Lines 99–106 in `redox/oxide-firmware/src/hal_impl/qspi.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [qspi](/redox/oxide-firmware/src/hal_impl/qspi.md) |
