---
okf_version: "0.2"
type: Function
title: flush
resource: oxide-firmware/src/hal_impl/transport_usb.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/hal_impl/transport_usb/flush
language: rust
---

# flush

## Signature

```rust
impl UsbCdcTransport<'a> { fn flush(&mut self) -> Result<(), Self::Error> }
```

## Type Parameters

- `'a`

## Source
Lines 67–69 in `oxide-firmware/src/hal_impl/transport_usb.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [transport_usb](/oxide-firmware/src/hal_impl/transport_usb.md) |
