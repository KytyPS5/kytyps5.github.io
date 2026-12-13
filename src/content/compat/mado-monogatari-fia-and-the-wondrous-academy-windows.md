---
title: "MADO MONOGATARI: Fia and the Wondrous Academy"
titleId: "PPSA27946"
status: "in-game"
testedVersion: "KytyPS5-2026-12-04-d3e3251-4-g3d78ecec5"
testedDate: "2026-12-11"
os: "windows"
hardware: "Intel 13th Gen Core i7-13700K / NVIDIA GeForce RTX 4070 Ti, driver 621.01 / 31.7 GB RAM / 11.7 GB VRAM"
screenshots: ["https://github.com/user-attachments/assets/7ac1818c-d25a-460f-aa4f-4c64f987acd1","https://github.com/user-attachments/assets/475e451b-0cdf-4ff6-90c3-d99e98a4c2f3","https://github.com/user-attachments/assets/219dc746-c9fe-4aae-846d-d1af4cc2dcdb","https://github.com/user-attachments/assets/a4a2886b-3f02-4708-9861-2291d3a2ef22"]
---

The game worked very well, but after some times, the game crashed.

**Crash error:**
```
--- Guest fault context ---
thread: Job.Worker 9
rax=0000000000000285 rbx=0000007eafff7eff rcx=0000000000000000 rdx=000000026fa68470
rsi=0000000000000000 rdi=000000026f06eec0 rbp=0000000000000000 rsp=00000007ee193dd8
r8 =0000000000000001 r9 =0000000000000020 r10=0000007eafbf767b r11=0000000000000001
r12=0000000901b5c540 r13=0000000000000000 r14=0000007eafbf363b r15=00000002735e1da0
code (pc-48 .. pc+48, fault at byte 48):
 41 ff c8 75 d8 e9 f3 fe ff ff 0f 1f 00 48 85 c0
 0f 84 b7 00 00 00 48 39 d0 0f 84 ae 00 00 00 48
 8b 74 24 e0 44 8b 44 24 cc 4c 8b 78 38 8b 40 40
 4c 8b 0e 49 c1 e0 04 49 01 f1 49 8b 77 18 c4 01
 78 10 04 08 4c 8d 0c 40 49 c1 e1 04 c4 21 38 c2
 0c 0e 04 c4 21 78 11 04 0e c4 c1 78 50 e9 40 f6
stack:
  0000000212d405e0 0000000212d40738 000000000000013a 0000000000000002
  0000000000000000 00000007ee193eb0 0000000900e0b73b 0000000000000000
  0000000000000000 00000007ee193eb0 00000001404d997e 0000000901c5a0b8
  0000000000000002 ffffffffffffffff 000000000007ffff deadbeef00000007
  0000000900a28097 0000000000000000 0000000000000000 0000000000000000
  0000000212d405e0 0000000000000002 0000000000000001 0000000000000000
  000000000000013a 0000000213a3cd20 0000000213946780 00000007ee193f00
  0000000900a276af 0000000000000000 0000000213946780 0000000000000000
--- Build ---
Source build 3d78ece
--- Error ---
Unhandled host exception: type=1 code=3221225477 pc=0x0000000900df02d3 access=1 address=0x0000000000000000
 in D:\Progetti\KytyPS5\src\loader\runtimeLinker.cpp:702
```

## Steps to reproduce

1. Open KytyPS5.
2. Boot the game.
3.

## Expected behavior

No crash

> Source: [KytyPS5 issue #2746](https://github.com/KytyPS5/KytyPS5/issues/2746)
