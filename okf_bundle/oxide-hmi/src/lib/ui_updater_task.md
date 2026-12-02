---
okf_version: "0.2"
type: Function
title: ui_updater_task
description: "[task]"
resource: oxide-hmi/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hmi"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-hmi/src/lib/ui_updater_task
language: rust
---

# ui_updater_task

[task]

## Signature

```rust
pub fn ui_updater_task(
    channel: &'static Channel<embassy_sync::blocking_mutex::raw::NoopRawMutex, VehicleTelemetry, 16>,
)
```

## Decorators

- `task`

## Visibility

- `pub`

## Docstring

[task]

## Source
Lines 10–28 in `oxide-hmi/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/oxide-hmi/src/lib.md) |
