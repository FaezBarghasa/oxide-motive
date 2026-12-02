---
okf_version: "0.2"
type: Function
title: serial_task
resource: oxide-host/src/main.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/main/serial_task
language: rust
---

# serial_task

## Signature

```rust
fn serial_task(
    ui_tx: mpsc::Sender<TelemetryFrame>,
    log_tx: mpsc::Sender<String>,
    mut mcu_rx: mpsc::Receiver<HostToMcu>,
)
```

## Source
Lines 38–74 in `oxide-host/src/main.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [src](/oxide-host/src/main.md) |
| called_by | [main](/oxide-host/src/main/main.md) |
