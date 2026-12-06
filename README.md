# M6D HE-Control

**An AI-based smart wheelchair driven by head movement and voice commands.**

Graduation project, Electronics and Communications Engineering, Future Higher Institute of Engineering, academic year 2025-2026. Built by a team of seven students.

> **This is a showcase repository, not the full source.** It holds a short summary, a few annotated excerpts from the code, and notes on the hardware and design. The complete source and the thesis stay with the team. Nothing here is a runnable program on its own.

## What it does

The chair is driven by two independent input paths that share one on-screen interface:

- **Head control.** A camera watches the user's head. The angle of the face becomes cursor movement on screen, smoothed so it does not jitter.
- **Voice control.** Offline speech recognition, so it works without a network, understands a fixed set of commands: move, stop, lock, open settings, switch inputs.
- **HUD.** A full-screen interface with large buttons. The cursor is pulled toward a button as it approaches, and a dwell timer activates it without a click.
- **Road view.** A second camera feeds the road into the corner of the HUD, so the user can see where they are going while looking at the buttons.
- **Safety interlock.** Head and voice cannot both be switched off, and a voice command takes priority over head hover for a short window.

The point of the project is a chair that a person with no limb movement can operate alone, built on a low budget.

## How the pieces fit

| File | What it does |
|---|---|
| `app.py` | Entry point. Reads the camera settings, starts the tracking engine, launches the road camera as a separate process, then opens the HUD. |
| `TrackingEngine.py` | MediaPipe face landmarks to head orientation, head orientation to screen coordinates, with magnetic snapping near buttons. |
| `OneEuroFilter.py` | The smoothing filter that turns raw head angles into a steady cursor. |
| `TrackerUI.py` | The HUD: buttons, hover and dwell, settings, input toggles, the safety interlock. |
| `VoiceControl.py` | Offline speech recognition on a background thread, matched against a command vocabulary. |
| `RoadCam.py` | The road camera process, kept separate so it cannot slow the HUD. |
| `settings.json`, `voice_commands.json` | Runtime settings and the voice vocabulary. |

More detail in [HOW-IT-WORKS.md](HOW-IT-WORKS.md) and [HARDWARE.md](HARDWARE.md).

## Code excerpts

Six short, annotated pieces, chosen to show how the system is put together. They are excerpts, not whole files, and about 15 percent of the code: [CODE-EXCERPTS.md](CODE-EXCERPTS.md).

1. Startup and the two-process split
2. Head landmarks to a cursor on screen
3. Why the cursor does not shake
4. Offline voice commands
5. The safety interlock
6. The road camera as its own process

## Stack

Python 3 · MediaPipe · OpenCV · Vosk · NumPy · tkinter · pyautogui · sounddevice

## Hardware

Raspberry Pi 4 Model B, an Arduino board for the low-level motor work, two BTS7960 motor drivers, a 12/24 V battery with a buck converter, two cameras. See [HARDWARE.md](HARDWARE.md).

## Status

Showcase. The team keeps the full source and the thesis; this repository is here to show what was built and how it was reasoned about.

## Credits

Team project of seven students, supervised by Dr. Doaa Gad and Eng. Arwa Mohamed. Contributor names are added with each person's agreement.

**My role:** the control part.
