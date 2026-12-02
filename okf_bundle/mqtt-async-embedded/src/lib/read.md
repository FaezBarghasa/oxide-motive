---
okf_version: "0.2"
type: Function
title: read
resource: mqtt-async-embedded/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:mqtt-async-embedded"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: mqtt-async-embedded/src/lib/read
language: rust
---

# read

## Signature

```rust
impl MockReader { fn read(&mut self, buf: &mut [u8]) -> Result<usize, embedded_io_async::ReadExactError<()>> }
```

## Source
Lines 303–308 in `mqtt-async-embedded/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/mqtt-async-embedded/src/lib.md) |
