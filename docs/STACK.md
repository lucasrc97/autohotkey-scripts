# STACK.md

## Project

A collection of AutoHotkey v2 scripts for Windows, one folder per script.

## Kickoff Decisions

Recorded from the existing repository on 2026-12-08; no kickoff was run.

- Preset: script. Project size: small (`docs/STACK.md`). Windows 10 (1809+) and 11 only.
- No tests, no build: each script runs from its `.ahk` file.
- README: English, short; one README per script folder.

## Stack

- AutoHotkey v2: small hotkey and GUI tools with no install beyond the AutoHotkey runtime.
- Windows Core Audio called through COM vtables (`IAudioEndpointVolume`, `ISimpleAudioVolume`, `IAudioSessionManager2`) instead of external tools.

## Conventions

- One folder per script, with its own `README.md`; list each script in the root `README.md`.
- Settings live in an `.ini` file next to the script, created on first save and never tracked (`.gitignore`).
- Code comments and identifiers are in Brazilian Portuguese.
- Microphone mute goes through the device (`IAudioEndpointVolume`), so the device stays active and apps keep the microphone after unmuting.
