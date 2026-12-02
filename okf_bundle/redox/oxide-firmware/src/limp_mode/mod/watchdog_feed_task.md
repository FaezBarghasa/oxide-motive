---
okf_version: "0.2"
type: Function
title: watchdog_feed_task
description: "[embassy_executor::task]"
resource: redox/oxide-firmware/src/limp_mode/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/limp_mode/mod/watchdog_feed_task
language: rust
---

# watchdog_feed_task

[embassy_executor::task]

## Signature

```rust
pub fn watchdog_feed_task(mut watchdog: IndependentWatchdog<'static, embassy_stm32::peripherals::IWDG>)
```

## Decorators

- `embassy_executor::task`

## Visibility

- `pub`

## Docstring

[embassy_executor::task]

## Source
Lines 8–18 in `redox/oxide-firmware/src/limp_mode/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [limp_mode](/redox/oxide-firmware/src/limp_mode/mod.md) |
