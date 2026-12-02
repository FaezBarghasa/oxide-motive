---
okf_version: "0.2"
type: Function
title: read_input
resource: oxide-host/src/platform/gpio.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/platform/gpio/read_input
language: rust
---

# read_input

## Signature

```rust
impl UniversalGpioManager { pub fn read_input(&self, line_offset: u32) -> Result<bool> }
```

## Visibility

- `pub`

## Source
Lines 22–27 in `oxide-host/src/platform/gpio.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [gpio](/oxide-host/src/platform/gpio.md) |
