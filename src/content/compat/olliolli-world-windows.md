---
title: "OlliOlli World"
titleId: "PPSA02327"
status: "in-game"
testedVersion: "KytyPS5-2026-12-04-d3e3251-4-g3d78ecec5"
testedDate: "2026-12-12"
os: "windows"
hardware: "Intel 13th Gen Core i7-13700K / NVIDIA GeForce RTX 4070 Ti, driver 621.01 / 31.7 GB RAM / 11.7 GB VRAM"
screenshots: ["https://github.com/user-attachments/assets/bcee1201-346c-425a-b347-7fa9fbeab89b","https://github.com/user-attachments/assets/abd2dd9f-1483-41a5-a889-c1f284818749","https://github.com/user-attachments/assets/7ac86b64-9e74-430a-986e-6ac1ef0b2264"]
---

The game enter in game, and work very good.

But some times the game crash at start (doesn't boot).
Crash error:
```
--- Guest fault context ---
thread: MainThread
rax=00000000fffffffc rbx=00000000fffffff7 rcx=00000000000079e0 rdx=0000000000009100
rsi=0000000220879f70 rdi=00000000000003cf rbp=ffffffffffffffff rsp=00000007efdecca8
r8 =00000000fffffffc r9 =00000000fffffff7 r10=0000000000000000 r11=000000000000001c
r12=00000006000003d9 r13=0000000000000000 r14=00000006000003da r15=00000006000003f7
code (pc-48 .. pc+48, fault at byte 48):
 8d b9 58 ff 48 8d 64 24 80 8b 44 16 3c 48 8d a4
 24 80 00 00 00 48 8d 64 24 80 8b 5c 16 38 48 8d
 a4 24 80 00 00 00 e9 7f b9 58 ff 48 8d 64 24 80
 c4 c1 7a 10 04 0a 48 8d a4 24 80 00 00 00 e9 86
 b9 58 ff 48 8d 64 24 80 c4 c1 7a 10 44 02 04 48
 8d a4 24 80 00 00 00 e9 2b ba 58 ff 48 8d 64 24
stack:
  0000000000000000 0000000000000000 0000000000000000 0000000000000000
  0000000000000000 0000000000000000 0000000000000000 0000000000000000
  0000000000000000 0000000000000000 0000000000000000 000000010000046b
  00000000ffffffe3 0000000000000028 000000000000000b 0000000100000156
  0000000100000140 000000010000014b 000000000000001d 000000000000001c
  0000000000000012 fffffffffffffc7c 0000000000000001 00000002359e71d0
  0000000000000000 0000000210b986a0 0000000000000026 00000007efdecdd0
  0000000900d3c1c8 0000000000000000 0000000211e36a00 00000000fffffffe
--- Build ---
Source build 3d78ece
--- Error ---
Unhandled host exception: type=1 code=3221225477 pc=0x0000000901da1244 access=1 address=0x00000000000079e0
 in D:\Progetti\KytyPS5\src\loader\runtimeLinker.cpp:702
```

## Steps to reproduce

1. Open KytyPS5.
2. Boot the game.
3.

## Expected behavior

No crash at start.

> Source: [KytyPS5 issue #2783](https://github.com/KytyPS5/KytyPS5/issues/2783)
