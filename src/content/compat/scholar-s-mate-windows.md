---
title: "Scholar's Mate"
titleId: "PPSA25391"
status: "doesnt-boot"
testedVersion: "KytyPS5-2026-12-04-d3e3251-4-g3d78ecec5"
testedDate: "2026-12-11"
os: "windows"
hardware: "Intel 13th Gen Core i7-13700K / NVIDIA GeForce RTX 4070 Ti, driver 621.01 / 31.7 GB RAM / 11.7 GB VRAM"
---

The game crash at start whit this error:

```
--- Build ---
Source build 3d78ece
--- Error ---
unknown cx reg at 001a7: 0x210
 in D:\Progetti\KytyPS5\src\graphics\guest_gpu\command_processor\pm4Handlers.cpp:1037
```

## Steps to reproduce

1. Open KytyPS5.
2. Boot the game.
3.

## Expected behavior

No crash, the start of the game.

> Source: [KytyPS5 issue #2744](https://github.com/KytyPS5/KytyPS5/issues/2744)
