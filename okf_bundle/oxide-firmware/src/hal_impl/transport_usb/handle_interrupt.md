---
okf_version: "0.2"
type: Function
title: handle_interrupt
description: This would be called in the USB interrupt handler
resource: oxide-firmware/src/hal_impl/transport_usb.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/hal_impl/transport_usb/handle_interrupt
language: rust
---

# handle_interrupt

This would be called in the USB interrupt handler

## Signature

```rust
impl UsbCdcTransport<'a> { pub fn handle_interrupt(&mut self) }
```

## Type Parameters

- `'a`

## Visibility

- `pub`

## Docstring

This would be called in the USB interrupt handler

## Source
Lines 43–45 in `oxide-firmware/src/hal_impl/transport_usb.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [transport_usb](/oxide-firmware/src/hal_impl/transport_usb.md) |
