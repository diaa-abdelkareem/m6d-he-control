# Hardware

Summarised from the project thesis, which has the full justification and the measurements.

## Processing

- **Raspberry Pi 4 Model B** as the main computer: cameras, head tracking, speech recognition, the interface.
- **Arduino (Uno / Nano)** for the low-level timing that a general-purpose OS is bad at, driving the motor signals.

The thesis compares the two platforms on processing, memory, I/O and timing before choosing to split the work between them.

## Power

A 12/24 V battery pack, with a buck converter for the 5 V the Pi needs. The thesis has a section on battery placement because it moves the centre of gravity.

## Actuation

- Two DC motors, one per side.
- Two **BTS7960** H-bridge driver modules, one per motor, each with left and right enable and PWM inputs. This is what gives independent left and right speed, and therefore turning.

## Sensing

- One camera for head tracking.
- One camera for the road view shown inside the HUD.

## Mechanical

The chassis, motor mounts, brackets and the enclosure were designed in CAD and printed, and the assembly procedure, load distribution and stress analysis are in the thesis. A printable model is kept with the team.

## Communication between the parts

Four paths, described in the thesis: GPIO between the Pi and the Arduino, the USB cameras over V4L2, Python threads inside the application, and a Flask/Socket.IO web remote for monitoring.

---

*Fill in from the thesis before publishing: exact motor model and gear ratio, battery capacity, the CAD screenshots, and the final cost table.*
