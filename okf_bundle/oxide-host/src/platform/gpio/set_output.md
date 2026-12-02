---
okf_version: "0.2"
type: Function
title: set_output
resource: oxide-host/src/platform/gpio.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/platform/gpio/set_output
language: rust
---

# set_output

## Signature

```rust
impl UniversalGpioManager { pub fn set_output(&self, line_offset: u32, value: bool) -> Result<()> }
```

## Visibility

- `pub`

## Source
Lines 15–20 in `oxide-host/src/platform/gpio.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [gpio](/oxide-host/src/platform/gpio.md) |
