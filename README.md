# WALL-E Robot — Wi-Fi Controlled, Simulation-First Build

**Ongoing project.** Designed and verified in software first; hardware build in progress next.

A 3D-printed tracked WALL-E that takes every instruction over Wi-Fi. The robot only executes; a laptop does the thinking — web control page, typed commands, animations and live camera.

**Status:** Ongoing · CAD, electrical design, simulations and software complete · parts and printing next
**Type:** Personal, non-commercial project · 3D design based on the open-source [chillibasket WALL-E replica](https://github.com/chillibasket/walle-replica) by Simon Bluett. WALL-E is a Disney/Pixar character.

![motion study](media/walle_motion_study.gif)

| Assembled model | Electronics placement |
|---|---|
| ![pose](media/pose_cad.png) | ![electronics](media/electronics_v2.png) |

## What's done

**Mechanical — SolidWorks**
- 319-part assembly turned into a working motion model: 17 joints, 17 data-driven motors, 28 s animation.
- Interference detection on every joint → safe servo limits for calibration.
- Mass (2.7–3.2 kg), tipping stability (safe on slopes under 15°), drive torque and servo load checks.
- C# SolidWorks API tools build and verify the study automatically.

**Electrical — KiCad + simulation**
- Wiring design for ESP32, ESP32-CAM, two DRV8871 motor drivers, 7 servos and battery sensing (ERC clean).
- Power, motor, battery and logic simulations in LTspice and Python:

| Supply rails under load | Motor driver current | Battery run time |
|---|---|---|
| ![rails](media/sim_power_rails.png) | ![motor](media/sim_motor.png) | ![runtime](media/sim_runtime.png) |

- Findings acted on: motor driver current limit (30 k → 43 k), higher low-battery thresholds, I2C at 100 kHz. ~2.7 h run time in normal use. 20 of 20 safety-logic scenarios pass.

**Software**
- ESP32 robot firmware and ESP32-CAM firmware (both compile).
- Python laptop server: browser control page, command language ("wake up, forward 2, wave"), animations, camera stream, sign-in and tokens.
- Fail-safe: motors stop within 0.3 s if the link drops. 13 automated tests pass against a simulated robot.

**Budget:** core build about PKR 52,000.

## Next
Bench-test one motor and driver → print parts → assemble in phases → calibrate servos → first drive.

## Tech stack
SolidWorks (Motion, interference, API) · KiCad · LTspice · Python · C# · ESP32 / ESP32-CAM · WebSockets

---
*Part of [Muhammad Mubeen Hassan's](https://github.com/mubeenhassanmeer) robotics portfolio.*
