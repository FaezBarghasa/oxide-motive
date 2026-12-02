---
okf_version: "0.2"
type: Function
title: new
resource: redox/oxide-firmware/src/hal_impl/qspi.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/hal_impl/qspi/new
language: rust
---

# new

## Signature

```rust
impl QspiDriver<'d> { pub fn new(
        qspi: embassy_stm32::peripherals::QUADSPI,
        dma: embassy_stm32::dma::DMA1_CH0,
        sck: embassy_stm32::peripherals::PB2,
        cs: embassy_stm32::peripherals::PG6,
        io0: embassy_stm32::peripherals::PF8,
        io1: embassy_stm32::peripherals::PF9,
        io2: embassy_stm32::peripherals::PF7,
        io3: embassy_stm32::peripherals::PF6,
    ) -> Self }
```

## Type Parameters

- `'d`

## Visibility

- `pub`

## Source
Lines 13–37 in `redox/oxide-firmware/src/hal_impl/qspi.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [qspi](/redox/oxide-firmware/src/hal_impl/qspi.md) |
