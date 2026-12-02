---
okf_version: "0.2"
type: Function
title: main
description: "[tokio::main]"
resource: oxide-host/src/main.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/main/main
language: rust
---

# main

[tokio::main]

## Signature

```rust
fn main() -> Result<()>
```

## Decorators

- `tokio::main`

## Docstring

[tokio::main]

## Source
Lines 17–36 in `oxide-host/src/main.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [src](/oxide-host/src/main.md) |
| calls | [serial_task](/oxide-host/src/main/serial_task.md) |
| calls | [logger_task](/oxide-host/src/main/logger_task.md) |
