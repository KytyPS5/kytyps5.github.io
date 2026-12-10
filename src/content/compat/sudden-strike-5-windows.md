---
title: "Sudden Strike 5"
titleId: "PPSA34619"
status: "main-menu"
testedVersion: "KytyPS5-2026-12-04-d3e3251-4-g3d78ecec5"
testedDate: "2026-12-07"
os: "windows"
hardware: "Intel 13th Gen Core i7-13700K / NVIDIA GeForce RTX 4070 Ti, driver 621.01 / 31.7 GB RAM / 11.7 GB VRAM"
---

The game crash before gameplay,

**error:**

```
Shaders: VS 16 | PS 31 | CS 112 | GS 0 | LS 0 | HS 0 | TES 0
--- Build ---
Source build 3d78ece
--- Fatal Error ---
Not implemented (result != vk::Result::eSuccess) in D:/Progetti/KytyPS5/src/graphics/host_gpu/renderer/cache/streamBuffer.cpp:89
```

## Steps to reproduce

1. Open KytyPS5.
2. Boot the game.
3.

## Expected behavior

No crash

> Source: [KytyPS5 issue #2709](https://github.com/KytyPS5/KytyPS5/issues/2709)
