---
okf_version: "0.2"
type: Function
title: handle_tx_dma_interrupt
description: This would be called in an interrupt to handle DMA completion
resource: oxide-firmware/src/hal_impl/transport_serial.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/hal_impl/transport_serial/handle_tx_dma_interrupt
language: rust
---

# handle_tx_dma_interrupt

This would be called in an interrupt to handle DMA completion

## Signature

```rust
impl DmaSerialTransport { pub fn handle_tx_dma_interrupt(&mut self) }
```

## Visibility

- `pub`

## Docstring

This would be called in an interrupt to handle DMA completion

## Source
Lines 49–51 in `oxide-firmware/src/hal_impl/transport_serial.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [transport_serial](/oxide-firmware/src/hal_impl/transport_serial.md) |
