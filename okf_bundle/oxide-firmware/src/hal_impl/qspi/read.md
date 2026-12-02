---
okf_version: "0.2"
type: Function
title: read
resource: oxide-firmware/src/hal_impl/qspi.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/hal_impl/qspi/read
language: rust
---

# read

## Signature

```rust
impl QspiFlash { fn read(&mut self, address: u32, buffer: &mut [u8]) -> Result<(), ()> }
```

## Source
Lines 38–40 in `oxide-firmware/src/hal_impl/qspi.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [qspi](/oxide-firmware/src/hal_impl/qspi.md) |
