---
okf_version: "0.2"
type: Function
title: uds_task
description: "[task]"
resource: oxide-uds/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-uds"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:40Z"
concept_id: oxide-uds/src/lib/uds_task
language: rust
---

# uds_task

[task]

## Signature

```rust
pub fn uds_task(
    mut client: MqttClient<'static, impl embedded_io_async::Read, impl embedded_io_async::Write>,
    request_channel: &'static Channel<embassy_sync::blocking_mutex::raw::NoopRawMutex, UdsRequest, 1>,
)
```

## Decorators

- `task`

## Visibility

- `pub`

## Docstring

[task]

## Source
Lines 12–44 in `oxide-uds/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/oxide-uds/src/lib.md) |
| calls | [handle_uds_request](/oxide-uds/src/lib/handle_uds_request.md) |
