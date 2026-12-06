# M6D HE-Control

**An AI-based smart wheelchair driven by head movement and voice commands.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-face%20tracking-0097A7)](https://developers.google.com/mediapipe)
[![Vosk](https://img.shields.io/badge/Vosk-offline%20speech-4B8BBE)](https://alphacephei.com/vosk/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/)
[![Status](https://img.shields.io/badge/status-showcase-6e7781)](#status)
[![Source](https://img.shields.io/badge/full%20source-with%20the%20team-lightgrey)](#what-is-not-here)

Graduation project · Electronics and Communications Engineering · Future Higher Institute of Engineering · academic year 2025-2026

<p align="center">
  <img src="assets/IMG_9513.jpeg" width="420" alt="M6D HE-Control: the wheelchair with its screen and control box">
</p>

> **This is a showcase repository, not the full source.** It holds a short summary, a few annotated excerpts from the code, and notes on the design and the hardware. The complete source and the thesis stay with the team.

## Contents

- [What it does](#what-it-does)
- [Demo](#demo)
- [Architecture](#architecture)
- [Modules](#modules)
- [Code excerpts](#code-excerpts)
- [Design decisions](#design-decisions)
- [Hardware](#hardware)
- [What is not here](#what-is-not-here)
- [Project and credits](#project-and-credits)
- [Status](#status)

## What it does

A powered wheelchair assumes the user can hold and steer a joystick. For a person with no limb movement that is not available. This project replaces the joystick with two inputs that need only the head and the voice, and puts a screen interface in between so the user always sees what is about to happen.

- **Head control.** A camera watches the head. The angle of the face becomes cursor movement on screen, smoothed so it does not jitter.
- **Voice control.** Offline speech recognition, so it works with no network. A fixed command set: move, stop, lock, open settings, switch inputs.
- **HUD.** A full-screen interface with large buttons. The cursor is pulled toward a button as it approaches, and a dwell timer activates it without a click.
- **Road view.** A second camera feeds the road into the corner of the HUD, so the user can see where they are going while looking at the buttons.
- **Safety interlock.** Head and voice cannot both be switched off, and a voice command takes priority over head hover for a short window.

## Demo

[The outdoor driving demo](assets/8789280670896906844.mp4) (MP4, 1.5 MB)

The chair driving outdoors under head control, with the screen mounted in front of the rider.

## Architecture

![Software architecture](assets/architecture.svg)

Both inputs end in the same place: the HUD issues the command, so the chair behaves the same whichever input the user reaches for, and the two inputs can guard each other.

## Modules

| File | Responsibility |
|---|---|
| `app.py` | Entry point. Reads the camera settings, starts the tracking engine, launches the road camera as a separate process, then opens the HUD. |
| `TrackingEngine.py` | MediaPipe face landmarks to head orientation, head orientation to screen coordinates, with magnetic snapping near buttons. |
| `OneEuroFilter.py` | The smoothing filter that turns raw head angles into a steady cursor. |
| `TrackerUI.py` | The HUD: buttons, hover and dwell, settings, input toggles, the safety interlock. |
| `VoiceControl.py` | Offline speech recognition on a background thread, matched against a command vocabulary. |
| `RoadCam.py` | The road camera process, kept separate so it cannot slow the HUD. |
| `settings.json`, `voice_commands.json` | Runtime settings and the voice vocabulary. |

## Code excerpts

Six annotated pieces, about 220 lines out of roughly 1,460 in the full source. They show decisions, not a runnable program.

| # | Excerpt | What it shows |
|---|---|---|
| 1 | [Startup and the two-process split](excerpts/01-startup-and-process-split.md) | Settings, engine start, and why the road camera is a child process |
| 2 | [Head landmarks to a cursor](excerpts/02-head-tracking-to-cursor.md) | Four landmarks, a cross product, yaw and pitch, screen mapping |
| 3 | [One Euro smoothing](excerpts/03-one-euro-smoothing.md) | The filter that keeps the cursor steady and still responsive |
| 4 | [Offline voice commands](excerpts/04-voice-command-matching.md) | Vosk on a thread, 0.1 s blocks, longest-first matching |
| 5 | [The safety interlock](excerpts/05-safety-interlock.md) | Two inputs that cannot both be disabled |
| 6 | [The road camera process](excerpts/06-road-camera-process.md) | Low priority, capped resolution, restartable |

## Design decisions

Four choices carry most of the design, each with the reasoning in [docs/how-it-works.md](docs/how-it-works.md):

- The road camera runs as its own process, because a second capture device in the UI process starved the interface.
- Smoothing uses a One Euro filter rather than a moving average, so the cursor is steady when the head is still and quick when it moves.
- Buttons are magnetic and fire on dwell, because there is no hand to press anything.
- The control loop has a watchdog, and the tracking thread is pinned, so a stall cannot leave the chair moving.

## Hardware

Raspberry Pi 4 Model B, an Arduino board for motor timing, two BTS7960 H-bridge drivers, two DC motors, a 12/24 V battery with a buck converter, and two cameras. Details, including what the thesis justifies and what it does not, are in [docs/hardware.md](docs/hardware.md). The wiring, pin by pin, is drawn in [docs/hardware.md](docs/hardware.md#wiring-pin-by-pin).

<p align="center">
  <img src="assets/IMG_9514.jpeg" width="360" alt="Inside the control box: Raspberry Pi, two BTS7960 motor drivers and the buck converter">
  <img src="assets/75a23e08-d776-4333-b675-809914467929.jpeg" width="360" alt="Wiring diagram: battery, buck converter, GPIO controller and the two BTS7960 modules">
</p>

## What is not here

- The Raspberry Pi and Arduino side, and the motor driver code.
- The Flask/Socket.IO web remote.
- The mechanical CAD and the enclosure.
- The thesis, and the full source.

The team keeps all of it. Nothing in this repository is a runnable program.

## Project and credits

A team project by seven students of the Electronics and Communications Engineering department, supervised by Dr. Doaa Gad and Eng. Arwa Mohamed. Teammates are credited by name once each of them agrees to it.

**My role:** the control part.

## Status

Showcase, and a snapshot rather than a maintained project. The code is the team's; no reuse licence is granted.
