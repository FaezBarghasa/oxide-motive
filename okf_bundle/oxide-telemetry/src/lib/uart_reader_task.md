---
okf_version: "0.2"
type: Function
title: uart_reader_task
description: "[task]"
resource: oxide-telemetry/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-telemetry"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: oxide-telemetry/src/lib/uart_reader_task
language: rust
---

# uart_reader_task

[task]

## Signature

```rust
pub fn uart_reader_task(
    mut reader: impl Read,
    channel: &'static TelemetryChannel,
)
```

## Decorators

- `task`

## Visibility

- `pub`

## Docstring

[task]

## Source
Lines 16–45 in `oxide-telemetry/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/oxide-telemetry/src/lib.md) |
