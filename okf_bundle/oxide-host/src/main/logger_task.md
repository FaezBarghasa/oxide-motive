---
okf_version: "0.2"
type: Function
title: logger_task
resource: oxide-host/src/main.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/main/logger_task
language: rust
---

# logger_task

## Signature

```rust
fn logger_task(mut rx: mpsc::Receiver<String>)
```

## Source
Lines 76–88 in `oxide-host/src/main.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [src](/oxide-host/src/main.md) |
| called_by | [main](/oxide-host/src/main/main.md) |
