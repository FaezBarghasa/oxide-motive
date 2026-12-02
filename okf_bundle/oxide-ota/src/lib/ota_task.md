---
okf_version: "0.2"
type: Function
title: ota_task
description: "[task]"
resource: oxide-ota/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-ota"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:40Z"
concept_id: oxide-ota/src/lib/ota_task
language: rust
---

# ota_task

[task]

## Signature

```rust
pub fn ota_task(
    mut client: MqttClient<'static, impl embedded_io_async::Read, impl embedded_io_async::Write>,
    manifest_channel: &'static Channel<embassy_sync::blocking_mutex::raw::NoopRawMutex, OtaManifest, 1>,
    chunk_channel: &'static Channel<embassy_sync::blocking_mutex::raw::NoopRawMutex, Vec<u8, 1024>, 1>,
)
```

## Decorators

- `task`

## Visibility

- `pub`

## Docstring

[task]

## Source
Lines 21–66 in `oxide-ota/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/oxide-ota/src/lib.md) |
