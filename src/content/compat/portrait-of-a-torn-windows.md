---
title: "Portrait of a Torn"
titleId: "PPSA34175"
status: "doesnt-boot"
testedVersion: "KytyPS5-2026-12-04-d3e3251-4-g3d78ecec5"
testedDate: "2026-12-12"
os: "windows"
hardware: "Intel 13th Gen Core i7-13700K / NVIDIA GeForce RTX 4070 Ti, driver 621.01 / 31.7 GB RAM / 11.7 GB VRAM"
---

The game crash at start.

Crash error:
`shader resource tracking: hash=0x3a6c104b5d3366e3 stage=compute pc=0x000001a4 buffer descriptor is not a valid runtime value; GPU-selected access requires a scalar, raw 8/16-bit, raw DWORD x1/x2/x3/x4, or formatted DWORD load in D:\Progetti\KytyPS5\src\graphics\shader\recompiler\ir\passes\ResourceTracking.cpp:653`

## Steps to reproduce

1. Open KytyPS5.
2. Boot the game.
3.

## Expected behavior

No crash at start

> Source: [KytyPS5 issue #2792](https://github.com/KytyPS5/KytyPS5/issues/2792)
