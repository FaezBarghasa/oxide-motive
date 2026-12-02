---
okf_version: "0.2"
type: Function
title: new
resource: oxide-host/src/gateway/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/gateway/mod/new
language: rust
---

# new

## Signature

```rust
impl NetworkGateway { pub fn new(mqtt_tx: mpsc::Sender<TelemetryFrame>, ws_tx: mpsc::Sender<AutotuneCycle>) -> Self }
```

## Visibility

- `pub`

## Source
Lines 28–30 in `oxide-host/src/gateway/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [gateway](/oxide-host/src/gateway/mod.md) |
