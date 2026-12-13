---
title: "PAW Patrol™: Dino World"
titleId: "PPSA28676"
status: "in-game"
testedVersion: "KytyPS5-2026-12-04-d3e3251-4-g3d78ecec5"
testedDate: "2026-12-11"
os: "windows"
hardware: "Intel 13th Gen Core i7-13700K / NVIDIA GeForce RTX 4070 Ti, driver 621.01 / 31.7 GB RAM / 11.7 GB VRAM"
screenshots: ["https://github.com/user-attachments/assets/35fce75f-ec70-49ae-94fb-40b0b0722e53","https://github.com/user-attachments/assets/53502f60-2276-4170-9892-a895af22f38b","https://github.com/user-attachments/assets/f6a8ab4f-f605-4a74-926d-40c61eba6f5d"]
---

The game starts and it's a bit playable. The frame rate gone up and down. And the VRAM use overreach the 13 GB in some areas. 
After 1 minute of gameplay the game crashed.

**Crash error:**
```
--- Guest fault context ---
thread: Foreground Worker #0
rax=0000000000000000 rbx=0000000000000000 rcx=00000000000000e0 rdx=0000001300161f80
rsi=0000000000000001 rdi=0000000000000003 rbp=00000007efa8b670 rsp=00000007efa8b648
r8 =00000007efa8b6e8 r9 =00000017001db2f0 r10=0000000000000000 r11=0000000000000000
r12=0000000000000000 r13=0000000000000000 r14=00000017001db390 r15=00000017001db3b0
code (pc-48 .. pc+48, fault at byte 48):
 05 00 00 4d 85 c9 0f 84 34 ff ff ff 41 89 f5 89
 f3 ff c6 41 c1 ed 02 83 e3 03 49 c1 e5 04 c1 e3
 02 4f 8d 1c 29 42 89 3c 1b 4c 8b 5d b8 4d 01 eb
 46 89 14 1b 4c 8b 5d c0 46 8b 54 22 04 4d 01 eb
 46 89 14 1b 4c 8b 55 c8 4c 8b 5d d0 4d 01 ea c4
 a1 7a 11 1c 13 4f 8d 14 2b c4 a1 7a 11 24 13 4f
stack:
  00000011c0d91980 00000015002a21c0 0000001600494c00 00000015003d9fc0
  0000000141beb258 00000007efa8b730 0000000903debec2 0000000000000005
  00000007efa8b801 00000007efa8b790 0000000903d6d43d 0000000000000000
  00000016001a9400 00000012400d0140 00000015002a21c0 0000000200031300
  00000011c0d91980 00000007efa8b6f0 0000000900a224af deadbeef00000007
  00000001411fbf24 00000007efa8b770 000000090344bd21 deadbeef00000007
  00000007efa8b8d0 00000015002a21c0 0000001600494c00 ffffffff00000000
  00000015007f18c0 00000007efa8b740 0000000903defea8 00000007efa8b750
--- Build ---
Source build 3d78ece
--- Error ---
Unhandled host exception: type=1 code=3221225477 pc=0x0000000903dec548 access=2 address=0x0000000000000000
 in D:\Progetti\KytyPS5\src\loader\runtimeLinker.cpp:702
```

## Steps to reproduce

1. Open KytyPS5.
2. Boot the game.
3.

## Expected behavior

No crash, less VRAM use.

> Source: [KytyPS5 issue #2747](https://github.com/KytyPS5/KytyPS5/issues/2747)
