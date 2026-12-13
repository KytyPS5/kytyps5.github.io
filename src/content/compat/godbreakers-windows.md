---
title: "GODBREAKERS"
titleId: "PPSA32175"
status: "main-menu"
testedVersion: "KytyPS5-2026-12-04-d3e3251-4-g3d78ecec5"
testedDate: "2026-12-12"
os: "windows"
hardware: "Intel 13th Gen Core i7-13700K / NVIDIA GeForce RTX 4070 Ti, driver 621.01 / 31.7 GB RAM / 11.7 GB VRAM"
---

The game crash whit this error:

```
--- Build ---
Source build 3d78ece
--- Error ---
shader CFG build failed: unsupported decoded instruction in CFG at pc 0x00001c54: 0x00001c54: unsupported family=VOP1 opcode=0x31 raw=[0x7e0c6303] reason=VOP1 opcode is not implemented in D:\Progetti\KytyPS5\src\graphics\shader\recompiler\frontend\cfg\ShaderCFG.cpp:43
```

## Steps to reproduce

1. Open KytyPS5.
2. Boot the game.
3.

## Expected behavior

No crash

> Source: [KytyPS5 issue #2786](https://github.com/KytyPS5/KytyPS5/issues/2786)
