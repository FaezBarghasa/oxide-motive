---
okf_version: "0.2"
type: Function
title: crank_edge
description: "[task(binds = TIM3_CH1, priority = 3, local = [trigger_decoder], shared = [rpm, angle, engine_state])]"
resource: oxide-firmware/src/main.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/main/crank_edge
language: rust
---

# crank_edge

[task(binds = TIM3_CH1, priority = 3, local = [trigger_decoder], shared = [rpm, angle, engine_state])]

## Signature

```rust
fn crank_edge(mut ctx: crank_edge::Context)
```

## Decorators

- `task(binds = TIM3_CH1, priority = 3, local = [trigger_decoder], shared = [rpm, angle, engine_state])`

## Docstring

[task(binds = TIM3_CH1, priority = 3, local = [trigger_decoder], shared = [rpm, angle, engine_state])]

## Source
Lines 92–98 in `oxide-firmware/src/main.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [src](/oxide-firmware/src/main.md) |
