---
okf_version: "0.2"
type: Function
title: receive_non_blocking
resource: oxide-firmware/src/hal_impl/transport_serial.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/hal_impl/transport_serial/receive_non_blocking
language: rust
---

# receive_non_blocking

## Signature

```rust
impl DmaSerialTransport { fn receive_non_blocking(&mut self, buf: &mut [u8]) -> Result<usize, Self::Error> }
```

## Source
Lines 73–84 in `oxide-firmware/src/hal_impl/transport_serial.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [transport_serial](/oxide-firmware/src/hal_impl/transport_serial.md) |
