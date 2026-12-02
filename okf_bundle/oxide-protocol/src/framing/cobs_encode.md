---
okf_version: "0.2"
type: Function
title: cobs_encode
description: Encodes a payload using COBS.
resource: oxide-protocol/src/framing.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-protocol"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: oxide-protocol/src/framing/cobs_encode
language: rust
---

# cobs_encode

Encodes a payload using COBS.

## Signature

```rust
pub fn cobs_encode(input: &[u8], output: &mut [u8]) -> Result<usize, FramingError>
```

## Visibility

- `pub`

## Docstring

Encodes a payload using COBS.
Output buffer must be at least `input.len() + (input.len() / 254) + 2` bytes.

## Source
Lines 13–47 in `oxide-protocol/src/framing.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [framing](/oxide-protocol/src/framing.md) |
