---
okf_version: "0.2"
type: Function
title: send_non_blocking
resource: oxide-firmware/src/hal_impl/transport_usb.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/hal_impl/transport_usb/send_non_blocking
language: rust
---

# send_non_blocking

## Signature

```rust
impl UsbCdcTransport<'a> { fn send_non_blocking(&mut self, data: &[u8]) -> Result<usize, Self::Error> }
```

## Type Parameters

- `'a`

## Source
Lines 51–57 in `oxide-firmware/src/hal_impl/transport_usb.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [transport_usb](/oxide-firmware/src/hal_impl/transport_usb.md) |
