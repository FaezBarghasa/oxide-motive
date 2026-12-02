---
okf_version: "0.2"
type: Function
title: run_compile_time_verifications
description: "[test]"
resource: redox/oxide-firmware/src/hal_impl/qspi.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/hal_impl/qspi/run_compile_time_verifications
language: rust
---

# run_compile_time_verifications

[test]

## Signature

```rust
fn run_compile_time_verifications()
```

## Decorators

- `test`

## Docstring

[test]

## Source
Lines 157–161 in `redox/oxide-firmware/src/hal_impl/qspi.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [qspi](/redox/oxide-firmware/src/hal_impl/qspi.md) |
| calls | [verify_read_command](/redox/oxide-firmware/src/hal_impl/qspi/verify_read_command.md) |
| calls | [verify_write_command](/redox/oxide-firmware/src/hal_impl/qspi/verify_write_command.md) |
| calls | [verify_erase_command](/redox/oxide-firmware/src/hal_impl/qspi/verify_erase_command.md) |
