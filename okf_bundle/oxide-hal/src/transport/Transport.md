---
okf_version: "0.2"
type: Class
title: Transport
description: "A generic interface for a communication channel (e.g., UART, USB CDC)."
resource: oxide-hal/src/transport.rs
tags:
  - "lang:rust"
  - "type:Class"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/transport/Transport
language: rust
---

# Transport

A generic interface for a communication channel (e.g., UART, USB CDC).

## Signature

```rust
pub trait Transport
```

## Visibility

- `pub`

## Docstring

A generic interface for a communication channel (e.g., UART, USB CDC).
Implementations should be non-blocking and suitable for use in interrupt contexts
or high-frequency polling loops.

## Source
Lines 6–33 in `oxide-hal/src/transport.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [transport](/oxide-hal/src/transport.md) |
