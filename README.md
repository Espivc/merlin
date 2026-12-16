# Merlin

![Merlin](media/photos/merlin.jpg)

**A billion steps to learn to walk. Now he dances.**

Merlin is a 15-servo robot duck being built in Singapore by Merli Labs. He learns in simulation first — reinforcement learning in MuJoCo / mjlab on an NVIDIA DGX Spark — then the best skills are tested, measured and kept only if they pass.

> Status: simulation. The real robot is being built. Every video is labelled simulation unless it shows real hardware.

## What Merlin can do in simulation

| Skill | Result | Body / date |
|---|---|---|
| Walk | 255/256 robots stayed up, 20s at 0.2 m/s | Isaac check, Dec 2026 |
| Get up / fall recovery | 100/100 rise, head level | Dec 2026 simulation gate |
| Sit-stand | 64/64 | Dec 2026 simulation gate |
| Object pick | 256/256, median lift 138mm | GATE-990, 990.0g body, Dec 2026 |
| Ball detector | 99.6% hits, 2.9mm median error | Dec 2026 simulation gate |
| Follow the ball (Isaac Sim) | 16/16, 0 falls | Dec 2026 simulation gate |
| Dance | 30s freestyle, 0 falls | Dec 2026 simulation gate |

Numbers are from our evaluation gates. See [Results](docs/results.md). Note: current body 989.2g, re-gate in progress, numbers update after keeper decision.

## How it works

- Body: 15 Feetech HD-1910 servos (10 legs, 4 neck/head, 1 mouth), stereo camera eyes, IMU, ToF distance sensor
- Brain training: MuJoCo + mjlab + RSL-RL, teacher-student training
- Computer: NVIDIA DGX Spark (GB10)
- Rule: simply is the key — few parts, simple assembly, built from parts you can buy here

Read [How it works](docs/how-it-works.md), [Journey](docs/journey.md), and [Hardware](docs/hardware.md).

## Technical

Training stack, teacher-student method, evaluation gates, contact-force study and real-robot safety tests: [Technical](docs/technical.md)

## Why

Hobby robotics should be easy to build in Southeast Asia. Merlin is the start — later, more animals, more bots, more embodied AI.

*Merlin is a hobby project by Merli Labs. Built with credit to Microduck (Pollen Robotics) and Kryakva, CC BY-NC-SA. See NOTICE.*
