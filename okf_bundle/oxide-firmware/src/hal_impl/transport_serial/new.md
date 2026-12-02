---
okf_version: "0.2"
type: Function
title: new
resource: oxide-firmware/src/hal_impl/transport_serial.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/hal_impl/transport_serial/new
language: rust
---

# new

## Signature

```rust
impl DmaSerialTransport { pub fn new(
        usart: Serial<pac::USART1>,
        dma: Dma<pac::DMA1>,
        tx_p: Producer<'static, u8, 1024>,
        rx_c: Consumer<'static, u8, 1024>,
    ) -> Self }
```

## Visibility

- `pub`

## Source
Lines 29–46 in `oxide-firmware/src/hal_impl/transport_serial.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [transport_serial](/oxide-firmware/src/hal_impl/transport_serial.md) |
