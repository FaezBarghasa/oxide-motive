---
okf_version: "0.2"
type: Function
title: new
resource: oxide-firmware/src/hal_impl/transport_usb.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/hal_impl/transport_usb/new
language: rust
---

# new

## Signature

```rust
impl UsbCdcTransport<'a> { pub fn new(
        usb: pac::OTG_FS,
        clocks: &stm32h7xx_hal::rcc::CoreClocks,
        pins: impl UsbPins<pac::OTG_FS>,
        usb_bus: &'static mut Option<usb_device::bus::UsbBusAllocator<UsbBus<pac::OTG_FS>>>,
    ) -> Self }
```

## Type Parameters

- `'a`

## Visibility

- `pub`

## Source
Lines 22–40 in `oxide-firmware/src/hal_impl/transport_usb.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [transport_usb](/oxide-firmware/src/hal_impl/transport_usb.md) |
