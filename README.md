# Merlin

![Merlin](media/photos/merlin.jpg)

**A billion steps to learn to walk. Now he dances.**

Merlin is a 15-servo robot duck built in Singapore by Merli Labs. He learns in simulation first — reinforcement learning in MuJoCo / mjlab on an NVIDIA DGX Spark — then the best skills are tested, measured and kept only if they pass.

> Status: simulation. The real robot is being built. Every video is labelled simulation unless it shows real hardware.

## What Merlin can do in simulation

| Skill | Result |
|---|---|
| Walk | 255/256 robots stayed up, 20s at 0.2 m/s |
| Get up / fall recovery | 100/100 rise, head level |
| Sit-stand | 64/64 |
| Object pick | 256/256, median lift 138mm |
| Ball detector | 99.6% hits, 2.9mm median error |
| Follow the ball (Isaac Sim) | 16/16, 0 falls |
| Dance | 30s freestyle, 0 falls |

Numbers are from our evaluation gates. See docs/results.md.

## How it works

- Body: 15 Feetech HD-1910 servos (10 legs, 4 neck/head, 1 mouth), stereo camera eyes, IMU, ToF distance sensor
- Brain training: MuJoCo + mjlab + RSL-RL, teacher-student training
- Computer: NVIDIA DGX Spark (GB10)
- Rule: simply is the key — few parts, simple assembly, built from parts you can buy here

Read docs/how-it-works.md and docs/journey.md.

## Technical

Training stack, teacher-student method, evaluation gates, contact-force study and real-robot safety tests: docs/technical.md

## Why

Hobby robotics should be easy to build in Southeast Asia. Merlin is the start — later, more animals, more bots, more embodied AI.

*Merlin is a hobby project by Merli Labs. Built with credit to Microduck (Pollen Robotics) and Kryakva, CC BY-NC-SA. See NOTICE.*
