---
title: "Out of Sight"
titleId: "PPSA28511"
status: "main-menu"
testedVersion: "KytyPS5-2026-12-04-d3e3251-4-g3d78ecec5"
testedDate: "2026-12-07"
os: "windows"
hardware: "Intel 13th Gen Core i7-13700K / NVIDIA GeForce RTX 4070 Ti, driver 621.01 / 31.7 GB RAM / 11.7 GB VRAM"
---

The game reach main menu, but crash before gameplay.

Crash error:
```
--- Guest fault context ---
thread: MainThread
rax=0000000000000160 rbx=0000001c802ee920 rcx=0000000000000a28 rdx=0000001cc03b0000
rsi=0000001c802edeac rdi=0000001cc02e8000 rbp=00000007efdf0d90 rsp=00000007efdf0d10
r8 =0000000000000a28 r9 =0000000000001060 r10=412bac1a410e36e0 r11=0000001c802edf24
r12=0000000000000000 r13=0000000000000139 r14=0000000000000548 r15=00000016402a3070
code (pc-48 .. pc+48, fault at byte 48):
 c5 e0 c4 e2 35 40 cc c5 fe 7f 44 24 80 c5 fe 6f
 44 24 e0 c4 e2 7d 25 e9 c4 e3 7d 39 c9 01 c4 e2
 7d 25 c9 c5 7d d4 c9 c5 fd d4 cd c4 c1 f9 7e ca
 c4 c1 7b 10 6a 04 c4 c1 7a 10 32 c4 c3 f9 16 ca
 01 c4 e3 7d 39 c9 01 c4 c3 f9 16 cb 01 c5 c8 16
 f5 c5 c8 c6 ed d8 c4 43 51 21 02 30 c4 c1 7b 10
stack:
  0000000c0000000c 0000000c0000000c 0000000c0000000c 0000000c0000000c
  00000007efdf0da0 0000000900e10d0e 0000000000000000 0000000000000000
  0000000000000000 0000000000000000 00000007efdf0dc0 0000001c80229eac
  0000000141beb258 0000000000000139 0000000000000548 00000016402a3070
  00000007efdf0e00 00000009042d0491 0000001cc02e8000 00000aaa00000a28
  0000000000000000 0000000000000000 0000001c802edeac 0000000000000548
  deadbeef00000007 0000000000000000 0000000000000656 00000016402a2da0
  00000014001208a0 0000000000000000 00000007efdf0ef0 00000009042cec08
--- Build ---
Source build 3d78ece
--- Error ---
Unhandled host exception: type=1 code=3221225477 pc=0x0000000900fe951e access=1 address=0xffffffffffffffff
 in D:/Progetti/KytyPS5/src/loader/runtimeLinker.cpp:702
```

## Steps to reproduce

1. Open KytyPS5.
2. Boot the game.
3.

## Expected behavior

No crash.

> Source: [KytyPS5 issue #2703](https://github.com/KytyPS5/KytyPS5/issues/2703)
