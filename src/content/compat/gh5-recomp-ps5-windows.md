---
title: "GH5 Recomp (PS5)"
titleId: "PPSA99305"
status: "logo"
testedVersion: "KytyPS5-2026-12-04-d3e3251-4-g3d78ecec5"
testedDate: "2026-12-08"
os: "windows"
hardware: "Intel 13th Gen Core i7-13700K / NVIDIA GeForce RTX 4070 Ti, driver 621.01 / 31.7 GB RAM / 11.7 GB VRAM"
---

The game crash before the logo screen.


Crash error:
```
Guest instruction patches: libc.prx not applied (function boundaries unavailable)
Unresolved import stub called: 9JYNqN6jAKI[libkernel][libkernel][Func]
Unresolved import stub called: smbQukfxYJM[LibcInternal][LibcInternal][Func]
Unresolved import stub called: smbQukfxYJM[LibcInternal][LibcInternal][Func]
Unresolved import stub called: smbQukfxYJM[LibcInternal][LibcInternal][Func]
--- Build ---
Source build 3d78ece
--- Error ---
Guest abort()
 in D:/Progetti/KytyPS5/src/libs/libC.cpp:246
```

Some missing import stub:

`Unresolved import stub called: 9JYNqN6jAKI[libkernel][libkernel][Func]` 
Implemented by AnyPS5 [sceKernelDebugOutText](https://github.com/boykopovar/AnyPS5/blob/dd1764cb80cb52a7680b4d1d0cdc290713bab5f7/core/libs/prx/libkernel/System/src/Notification.cpp#L49)
`Unresolved import stub called: smbQukfxYJM[LibcInternal][LibcInternal][Func]`
Implemented by AnyPS5 [getenv](https://github.com/boykopovar/AnyPS5/blob/dd1764cb80cb52a7680b4d1d0cdc290713bab5f7/core/libs/prx/libc/src/Environment.cpp#L129)

## Steps to reproduce

1. Open KytyPS5.
2. Boot the game.
3.

## Expected behavior

No missing function. No crash at start.

> Source: [KytyPS5 issue #2722](https://github.com/KytyPS5/KytyPS5/issues/2722)
