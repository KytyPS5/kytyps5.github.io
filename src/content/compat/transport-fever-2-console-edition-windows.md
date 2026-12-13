---
title: "Transport Fever 2: Console Edition"
titleId: "PPSA12361"
status: "main-menu"
testedVersion: "KytyPS5-2026-12-04-d3e3251-4-g3d78ecec5"
testedDate: "2026-12-11"
os: "windows"
hardware: "Intel 13th Gen Core i7-13700K / NVIDIA GeForce RTX 4070 Ti, driver 621.01 / 31.7 GB RAM / 11.7 GB VRAM"
---

The game have some problems.. by audio, stub function and som warnings. Before the gameplay the game crash.


errors and crash:
```
Unresolved import stub called: QjGCaJbRib4[ConvertKeycode][ConvertKeycode][Func]
WARNING: no GetEnv on target platform, returning for DISABLE_LAYER_AMD_SWITCHABLE_GRAPHICS_1

sceAudioOut2PortSetAttributes Error: 80268001: Invalid parameter.

Unresolved import stub called: QjGCaJbRib4[ConvertKeycode][ConvertKeycode][Func]

Thread did not respond to ping. Possible hang detected!

--- Build ---
Source build 3d78ece
--- Error ---
TextureCache: cross-format multisample image copy is unsupported
 in D:\Progetti\KytyPS5\src\graphics\host_gpu\renderer\cache\textureCache.cpp:579
```

## Steps to reproduce

1. Open KytyPS5.
2. Boot the game.
3.

## Expected behavior

No crash, no error, less warnings.

> Source: [KytyPS5 issue #2765](https://github.com/KytyPS5/KytyPS5/issues/2765)
