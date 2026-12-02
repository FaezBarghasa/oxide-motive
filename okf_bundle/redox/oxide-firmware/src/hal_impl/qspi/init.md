---
okf_version: "0.2"
type: Function
title: init
resource: redox/oxide-firmware/src/hal_impl/qspi.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/hal_impl/qspi/init
language: rust
---

# init

## Signature

```rust
impl QspiDriver<'d> { fn init(&mut self) -> Result<(), Self::Error> }
```

## Type Parameters

- `'d`

## Source
Lines 55–59 in `redox/oxide-firmware/src/hal_impl/qspi.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [qspi](/redox/oxide-firmware/src/hal_impl/qspi.md) |
