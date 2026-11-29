# Autonomous Microcontroller Vehicle

**Author:** Kyaw Linn Khant

![C++](https://img.shields.io/badge/C%2B%2B-Mbed_OS_2-00599C?style=flat-square&logo=cplusplus)
![STM32](https://img.shields.io/badge/STM32-Nucleo-03234B?style=flat-square&logo=stmicroelectronics)
![Bluetooth](https://img.shields.io/badge/Bluetooth-HM--10-0082FC?style=flat-square&logo=bluetooth)

A small wheeled robot on an STM32 Nucleo board that drives itself around obstacles, and switches at the press of a button to manual driving over Bluetooth. A four-servo robotic arm on top can be driven from the same Bluetooth link.

Portfolio page: [kyawlinnkhant.github.io/KyawLinnKhant/project.html?id=esd](https://kyawlinnkhant.github.io/KyawLinnKhant/project.html?id=esd)

---

## What is in this repo

There are two versions of the firmware, one per sensor set. Both are single Mbed C++ files (saved without a file extension).

| File | Sensors | Obstacle logic |
|------|---------|----------------|
| `ultra` | 3 ultrasonic rangers (front, left, right) | Distances in metres, smoothed with an exponential filter, then compared against a 20 cm "normal" and 10 cm "critical" threshold |
| `proximity + bt` | 3 analog proximity sensors (front, left, right) | Each reading is graded 0 (clear), 1 (normal) or 2 (critical) with thresholds of 0.6 and 0.9, and the three grades select one of the steering cases in a lookup `switch` |

## Behaviour

**Autonomous mode (default).** The robot drives forward while the path is clear. When an obstacle comes inside a threshold it backs off and turns away from it, toward the more open side when the front is blocked. It backs off further when the obstacle is inside the critical threshold.

**Manual mode.** Pressing the mode button (PB_5) stops the motors and toggles manual mode. Commands then come over the Bluetooth serial link (PA_9 / PA_10):

| Command | Action |
|---------|--------|
| `F` / `B` | Drive forward / reverse |
| `L` / `R` | Turn left / right |
| `1` | Rotate arm base |
| `2` | Raise shoulder |
| `3` | Bend elbow |
| `4` | Lower wrist |

## Hardware

- STM32 Nucleo board running Mbed
- L298N dual H-bridge driving two DC motors (IN1 to IN4 on D11 to D14, PWM enable on D10 and D15)
- Front, left and right distance sensors (ultrasonic or analog proximity, depending on the firmware version)
- HM-10 Bluetooth module
- Four SG90 servos for the arm: base, shoulder, elbow and wrist (PB_3, PB_4, PB_10, PA_8), driven at a 20 ms PWM period
- Push button for the mode switch

## Building

1. Create a new Mbed OS 2 project for your Nucleo board (Keil Studio Cloud or Mbed CLI).
2. Copy the contents of `ultra` or `proximity + bt` into `main.cpp`.
3. For the ultrasonic version, add an `ultrasonic` library that provides the `ultrasonic(trigger, echo, updateSpeed, timeout, callback)` class used in the code.
4. Build, flash, and pair a phone Bluetooth terminal app with the HM-10 to send the manual commands.
