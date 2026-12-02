---
okf_version: "0.2"
type: Function
title: new
resource: oxide-firmware/src/hal_impl/qspi.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/hal_impl/qspi/new
language: rust
---

# new

## Signature

```rust
impl QspiFlash { pub fn new(
        qspi: pac::QUADSPI,
        gpiod: pac::GPIOD,
        gpioe: pac::GPIOE,
        gpiof: pac::GPIOF,
        rcc: &mut rcc::CoreClocks,
    ) -> Self }
```

## Visibility

- `pub`

## Source
Lines 12–34 in `oxide-firmware/src/hal_impl/qspi.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [qspi](/oxide-firmware/src/hal_impl/qspi.md) |
