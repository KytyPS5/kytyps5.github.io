---
title: "The Rumble Fish 2"
titleId: "PPSA09141"
status: "doesnt-boot"
testedVersion: "KytyPS5-2026-12-04-d3e3251-4-g3d78ecec5"
testedDate: "2026-12-11"
os: "windows"
hardware: "Intel 13th Gen Core i7-13700K / NVIDIA GeForce RTX 4070 Ti, driver 621.01 / 31.7 GB RAM / 11.7 GB VRAM"
---

The game crash at start.

**Error:**
```
--- Guest fault context ---
thread: MainThread
rax=0000000000000000 rbx=0000000000000000 rcx=0000982b1cc7b83b rdx=0000000000010780
rsi=0000000000000000 rdi=0000000000000000 rbp=00000007efdf2d60 rsp=00000007efdf2c58
r8 =7ffffffffffffffc r9 =0000000000010780 r10=0000000200cfe330 r11=fffffffffffffff8
r12=00000009007274b0 r13=00000002002e7ea0 r14=0000000000000029 r15=00000007efdf2ca8
code (pc-48 .. pc+48, fault at byte 48):
 28 ff ff ff 48 ff c0 48 3d 00 10 00 00 72 04 48
 8b 7f f8 e8 78 1e 03 00 48 89 df e8 60 31 20 00
 0f 0b cc cc cc cc cc cc cc cc cc cc cc cc cc cc
 8b 47 08 c3 cc cc cc cc cc cc cc cc cc cc cc cc
 55 48 89 e5 41 56 53 48 8b 1f 49 89 fe 80 3b 00
 75 08 8b 7b 04 e8 96 38 20 00 48 89 df e8 2e 1e
stack:
  00000009000e88ae 0000000200100398 0000000200cfce10 0000000000000000
  00000001403929d1 0000000000000000 00000009007274b0 00000009007274b0
  00000002002e7ea0 0000000000000000 0000000000000000 0000000000000000
  0000000000000000 000000000000000f 0000000910007c5e 0000000000000000
  0000000000000000 0000000000000000 0000000000000000 000000000000000f
  0000000910007c5e 0000000000000000 0000000200cfe2a0 0000000000000000
  000000000000002c 000000000000002f 000000ff9f2afdc0 deadbeef00000007
  0000000200cfce20 000000ff9f2afd20 000000ff9f2afdc0 00000007efdf2da8
--- Build ---
Source build 3d78ece
--- Error ---
Unhandled host exception: type=1 code=3221225477 pc=0x00000009000abed0 access=1 address=0x0000000000000008
 in D:\Progetti\KytyPS5\src\loader\runtimeLinker.cpp:702
```

## Steps to reproduce

1. Open KytyPS5.
2. Boot the game.
3.

## Expected behavior

Start the game, whit no crash.

> Source: [KytyPS5 issue #2753](https://github.com/KytyPS5/KytyPS5/issues/2753)
