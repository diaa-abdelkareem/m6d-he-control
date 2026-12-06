# Hardware

Summarised from the project thesis, which has the full justification and the measurements, plus the wiring as the chair is actually built.

## Processing

- **Raspberry Pi 4 Model B** as the main computer: cameras, head tracking, speech recognition, the interface.
- The thesis evaluates an **Arduino Uno / Nano** for the low-level motor timing that a general-purpose OS is bad at. In the build as wired below, the BTS7960 driver modules are driven straight from the Pi's GPIO header.

## Power

A 12/24 V battery pack, with a buck converter down to the 5 V the Pi needs. The thesis has a section on battery placement because it moves the centre of gravity.

## Actuation

- Two DC motors, one per side.
- Two **BTS7960** H-bridge driver modules, one per motor, each with left and right enable and PWM inputs. This is what gives independent left and right speed, and therefore turning.

## Sensing

- One camera for head tracking.
- One camera for the road view shown inside the HUD.

## Wiring, pin by pin

```mermaid
flowchart LR
    BAT["12V/24V battery"]
    BUCK["5V buck converter"]
    BAT -- "12V IN" --> BUCK
    BUCK -- "5V OUT" --> PI["Raspberry Pi 4<br/>GPIO header"]

    PI -- "pin 32 / BCM 12" --> BUZ["Buzzer +"]

    subgraph A["Left motor driver"]
        LEN_A["L_EN"]
        REN_A["R_EN"]
        LPWM_A["LPWM"]
        RPWM_A["RPWM"]
        MODA["BTS7960<br/>module A"]
    end

    PI -- "pin 15 / BCM 22" --> LEN_A
    PI -- "pin 13 / BCM 27" --> REN_A
    PI -- "pin 12 / BCM 18" --> LPWM_A
    PI -- "pin 11 / BCM 17" --> RPWM_A
    LEN_A --> MODA
    REN_A --> MODA
    LPWM_A --> MODA
    RPWM_A --> MODA

    subgraph B["Right motor driver"]
        LEN_B["L_EN"]
        REN_B["R_EN"]
        LPWM_B["LPWM"]
        RPWM_B["RPWM"]
        MODB["BTS7960<br/>module B"]
    end

    PI -- "pin 24 / BCM 8" --> LEN_B
    PI -- "pin 22 / BCM 25" --> REN_B
    PI -- "pin 18 / BCM 24" --> LPWM_B
    PI -- "pin 16 / BCM 23" --> RPWM_B
    LEN_B --> MODB
    REN_B --> MODB
    LPWM_B --> MODB
    RPWM_B --> MODB

    BAT -- "B+ / B-" --> MODA
    BAT -- "B+ / B-" --> MODB
    MODA -- "M+ / M-" --> MOTA["Left motor"]
    MODB -- "M+ / M-" --> MOTB["Right motor"]
```

| Header pin | BCM | Signal | Goes to |
|---|---|---|---|
| 32 | 12 | Buzzer + | Buzzer |
| 15 | 22 | L_EN | Left module (A) |
| 13 | 27 | R_EN | Left module (A) |
| 12 | 18 | LPWM | Left module (A) |
| 11 | 17 | RPWM | Left module (A) |
| 24 | 8 | L_EN | Right module (B) |
| 22 | 25 | R_EN | Right module (B) |
| 18 | 24 | LPWM | Right module (B) |
| 16 | 23 | RPWM | Right module (B) |

Power: the battery feeds the buck converter, which feeds the Pi, and each BTS7960 module takes B+ / B- from the battery. Each module drives its own motor over M+ / M-.

## Mechanical

The chassis, motor mounts, brackets and the enclosure were designed in CAD and printed. The assembly procedure, load distribution and stress analysis are in the thesis. A printable model is kept with the team.

## Communication between the parts

Four paths, described in the thesis: GPIO between the Pi and the driver modules, the USB cameras over V4L2, Python threads inside the application, and a Flask/Socket.IO web remote for monitoring.

---

*Fill in from the thesis before publishing: exact motor model and gear ratio, battery capacity, the CAD screenshots, and the final cost table.*
