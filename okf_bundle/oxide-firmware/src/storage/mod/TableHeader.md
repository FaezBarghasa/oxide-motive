---
okf_version: "0.2"
type: Class
title: TableHeader
description: "[repr(C, packed)]"
resource: oxide-firmware/src/storage/mod.rs
tags:
  - "lang:rust"
  - "type:Class"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/storage/mod/TableHeader
language: rust
---

# TableHeader

[repr(C, packed)]

## Signature

```rust
pub struct TableHeader
```

## Decorators

- `repr(C, packed)`

## Visibility

- `pub`

## Docstring

[repr(C, packed)]

## Methods

- `magic`
- `version`
- `size`
- `crc32`
- `is_active`

## Source
Lines 7–13 in `oxide-firmware/src/storage/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [storage](/oxide-firmware/src/storage/mod.md) |
