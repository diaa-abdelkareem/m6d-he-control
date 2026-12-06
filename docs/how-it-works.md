# How it works

## The problem with a joystick

A powered wheelchair assumes the user can hold and steer a joystick. For a person with complete paralysis that is not available. The project replaces the joystick with two inputs that need only the head and the voice, and keeps a screen interface in between so the user always sees what is about to happen.

## Two inputs, one interface

Head tracking and voice do not talk to the motors directly. Both drive a cursor on a HUD, and the HUD is what issues the command. That design has three benefits:

1. Every action is visible before it happens, on a large button.
2. Voice and head share the same command set, so the chair behaves the same whichever input is used.
3. The two inputs can guard each other, which is what the safety interlock does.

## The chain, end to end

```
camera -> MediaPipe landmarks -> head orientation (yaw, pitch)
       -> OneEuroFilter -> screen coordinates -> magnetic snap to a button
       -> dwell timer -> command
voice  -> Vosk offline recogniser -> command vocabulary -> command
```

Commands from either path land in the same handler, which is why the two paths cannot fight each other.

## Design decisions worth knowing

- **Separate process for the road camera.** Opening a second camera in the same process starved the UI. The road camera runs as its own process at low priority, and the HUD can restart it.
- **Smoothing with a One Euro filter rather than a moving average.** It keeps the cursor steady when the head is still and responsive when the head moves, which a fixed average cannot do at the same time.
- **Magnetic buttons.** The cursor is pulled toward the nearest button with a force that grows as it gets closer, so a small head movement lands on the button instead of between two of them.
- **A dwell timer instead of a click.** No hand is available to press anything, so resting the cursor on a button for a set time activates it. The dwell time is adjustable from the settings menu.
- **A watchdog and CPU affinity.** The thesis describes pinning the tracking thread and a watchdog that stops the chair if the control loop stalls.

## What is not in this repository

The Raspberry Pi and Arduino side, the motor driver code, the web remote, and the mechanical CAD. Those belong to the team's full source.
