---
okf_version: "0.2"
type: Function
title: timer_compare
description: "[task(binds = TIM2, priority = 4, local = [timer, gpio, scheduler])]"
resource: oxide-firmware/src/main.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/main/timer_compare
language: rust
---

# timer_compare

[task(binds = TIM2, priority = 4, local = [timer, gpio, scheduler])]

## Signature

```rust
fn timer_compare(ctx: timer_compare::Context)
```

## Decorators

- `task(binds = TIM2, priority = 4, local = [timer, gpio, scheduler])`

## Docstring

[task(binds = TIM2, priority = 4, local = [timer, gpio, scheduler])]

## Source
Lines 71–89 in `oxide-firmware/src/main.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [src](/oxide-firmware/src/main.md) |
