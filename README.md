# Canards Flight Computer PCB

A 4-layer flight computer for MetRocketry's canard roll-control system, designed in KiCad. It reads the rocket's motion sensors, tracks its position, sends telemetry to the ground, and powers the servos that steer the canard fins.

<p align="center">
  <img src="https://github.com/user-attachments/assets/243b6694-8d06-4e03-a556-ac10d57bade1" alt="PCB layout" width="600">
</p>

## What it does

- **Senses motion and altitude.** STM32 (Arm Cortex-M4) talking to an IMU, magnetometer and barometer over SPI and I2C.
- **Tracks the rocket and talks to the ground.** A GPS module and a LoRa transceiver over SPI give downlink telemetry up to 45k ft.
- **Logs flight data.** A microSD card on a 4-bit SDIO bus.
- **Powers the canards.** Battery input with reverse-polarity and ESD protection, a regulated 3.3 V rail, and a switched servo rail that the firmware only turns on when the canards are active.

## Design highlights

- **4 layers:** inner layers are dedicated power and ground planes, so signal layers get a solid return path.
- **50 ohm RF traces** to the GPS and radio antennas, to keep signal reflections down.
- **SDIO length matching:** all six SD traces are matched within 2.5 mm so the signals arrive together.
- **Lessons learned:** fitting a large off-the-shelf module made routing tight, and rev 1 had a diode placed backwards, which was fixed in the next revision.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e3498548-4de6-4a58-a2a3-7e7fdc3e95d6" alt="PCB 3D render" width="600">
</p>

**Tools:** KiCad (schematic, layout, 3D)

## Opening the project

Open `Control Systems.kicad_pro` in KiCad 8 or newer. Custom symbols and footprints are in `Libs/`.

## Related

- [Canards-Software](https://github.com/etthann/Canards-Software): the firmware that runs on this board
- Built for [MetRocketry](https://www.linkedin.com/company/metrocketry/)
