---
okf_version: "0.2"
type: Function
title: mqtt_publisher_task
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
concept_id: oxide-telemetry/src/lib/mqtt_publisher_task
language: rust
---

# mqtt_publisher_task

[task]

## Signature

```rust
pub fn mqtt_publisher_task(
    mut client: MqttClient<'static, impl Read, impl embedded_io_async::Write>,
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
Lines 48–63 in `oxide-telemetry/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/oxide-telemetry/src/lib.md) |
