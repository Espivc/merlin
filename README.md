# Merlin

![Merlin](media/photos/merlin.jpg)

**A billion steps to learn to walk. Now he dances.**

Merlin is a 15-servo robot duck being built in Singapore by Merli Labs — a small, red-and-white experiment in embodied AI: what happens when intelligence has to live in a body, deal with gravity, wobble, fall over, and get back up?

He learns in simulation first — reinforcement learning in MuJoCo / mjlab on an NVIDIA DGX Spark — then the best skills are cross-checked in NVIDIA Isaac Sim, measured, and kept only if they pass strict evaluation gates.

▶️ [YouTube @merli.ailabs](https://www.youtube.com/@merli.ailabs) · 📸 [Instagram @merli.ailabs](https://www.instagram.com/merli.ailabs/)

> **Status: simulation.** The real robot is being built. Every video is labelled simulation unless it shows real hardware. Honest labels, always — no sim-to-real magic tricks.

## The story: from nothing to a dancing duck

On **27 November 2026**, Merlin was nothing but a family idea in Singapore: *why not a duck?* Not a humanoid, not a warehouse arm — a duck. Ducks are funny, fearless, a little bit chaotic, and instantly likeable. If a robot is going to learn like a baby — fall, flail, try again — it may as well do it with a beak and some dignity to lose.

So we set ourselves a simple, stubborn question: **can a small, buildable robot learn physical skills the way animals do — by trying, failing, and trying again — instead of being programmed step by step?**

That is embodied AI, also called physical AI. A chatbot only has to be right in words. Merlin has to be right in the real world: balance on two feet, keep his head level, judge distance with his own eyes, pick up an object without toppling, and do it all with a body that has weight, delay, friction, and a mouth that can bite harder than it should. The body is not a costume for the AI. The body *is* part of the intelligence.

## History: nothing to now

| When | What happened |
|---|---|
| **27 Nov 2026** | **The origin.** A family idea in Singapore: build a robot duck that learns to walk. No robot, no code worth keeping — just a duck-shaped question. |
| **Late Nov – Dec 2026** | **Design.** Merlin takes shape on screen: 15 servos, stereo camera eyes, IMU, ToF distance sensor, 3D-printed red-and-white body. Our rule from day one: *simply is the key* — few parts, few screw sizes, simple assembly, parts you can actually buy here. The design froze as the **v8b body** (~990 g in simulation) so training numbers would mean something. |
| **Dec 2026** | **MuJoCo school.** Hundreds of virtual Merlins practised in MuJoCo / mjlab at the same time. Most fell. A lot. The ones that stayed up, walked straight, and kept their heads level scored better — and slowly, over a billion steps, walking emerged. Then sitting and standing. Then getting up after a fall. Then picking up objects. Then, because walking was apparently not enough, **dancing** — 30 seconds of freestyle, 0 falls, in simulation. |
| **Dec 2026** | **Isaac Sim cross-exam.** Skills learned in MuJoCo were re-tested in a second physics engine, NVIDIA Isaac Sim (PhysX), so we would know Merlin had learned to walk — not just learned MuJoCo's quirks. Walk held up: 255/256 robots stayed up for 20 s at 0.2 m/s. |
| **Dec 2026** | **Eyes open: vision.** A ball detector trained for Merlin's stereo cameras hit 99.6% (460/462) with 2.9 mm median error in simulation, and in Isaac Sim he followed the ball 16/16 with 0 falls. Seeing, judging distance, and walking toward something is where physical AI gets real. |
| **Dec 2026** | **Safety and rough edges.** The unglamorous work that matters: contact-force studies, fall-safety behaviour (FallSafe 64/64), kick recovery, rough-ground tests, battery-voltage sag checks, and a hard lesson — adding just +40 ms of servo delay made the walk fall apart, so delay compensation comes *before* any real-robot walking. His direct-drive jaw is a genuine pinch hazard, so it is treated like one. |
| **Dec 2026** | **Team missions.** At home, the missions kept getting harder — stand, walk, recover, find the ball, pick it up, dance — each one a small exam Merlin had to pass in simulation before we would call it a skill. No shortcuts, and no naming-and-shaming the mission setters. |
| **16 Dec 2026** | This public showcase repo goes live with the journey, hardware, results, and technical notes. |
| **17 Dec 2026** | **Merli Labs launch.** Merlin steps out in public — building in the open from Singapore, one step (of a billion) at a time. |
| **Now / next** | Print, assemble, and test the real servos safely; finish the re-gate on the current 989.2 g body; then carefully transfer skills from simulation to hardware. The first real steps will be wobbly. That is the point. |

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

## How Merlin learns (MuJoCo → Isaac)

Think of it as school, then an exam in a different building:

1. **MuJoCo / mjlab is the playground.** Hundreds of copies of Merlin practise in parallel with reinforcement learning (RSL-RL, PPO). Falling is cheap here, so he can fall a million times and learn from every one.
2. **Teacher–student training.** A "teacher" policy learns with privileged simulator knowledge; a "student" policy then learns to do the same job using only what the real robot can sense — IMU, joint positions and velocities, and the command it was given. The student is the one that has to survive on real hardware.
3. **Isaac Sim is the second opinion.** The same skills are checked in NVIDIA Isaac Sim / PhysX, a completely different physics engine. If Merlin only works in MuJoCo, he has memorised the playground, not learned to walk.
4. **Gates, not vibes.** A skill is only a "keeper" after passing fixed-seed evaluation gates — dozens to hundreds of robots, timed runs, fall and tilt checks. Fail the gate, and it does not ship, however cute the video looks.
5. **Training at home.** All of this runs on an NVIDIA DGX Spark (GB10) in Singapore. Physical AI does not have to start in a giant lab.

Read [How it works](docs/how-it-works.md) and [Journey](docs/journey.md).

## The body and the wiring

Merlin is designed to be built, not just admired:

- **15 × Feetech HD-1910 servos** — 10 in the legs, 4 in the neck/head, 1 driving the mouth/jaw directly (no linkage, which is why jaw safety gets its own respect).
- **Stereo camera eyes**, 65 mm apart, for depth from vision.
- **IMU** (LSM6DSV16X) so he knows which way is up — essential for a professional faller.
- **ToF distance sensor** (VL53L8CX) for close-range distance, including things stereo vision struggles with, like glass.
- **Radxa Zero 3W** as the onboard computer, running the trained policy (exported to ONNX) — the DGX Spark teaches, the little board on board performs.
- **Custom power-distribution PCB** feeding a **servo bus board**, plus an **audio amplifier** — because a duck that dances should probably make some noise.
- **3D-printed red-and-white body**, ~990 g in the frozen simulation model, designed around few parts and few screw sizes.

```text
  Battery
     │
     ▼
  Custom power-distribution PCB ──► Servo bus board ──► 15× HD-1910 servos
     │                                                    (10 legs · 4 neck/head · 1 mouth)
     ▼
  Radxa Zero 3W (onboard brain, ONNX policy)
     ├── Stereo cameras (65 mm baseline)
     ├── IMU  LSM6DSV16X
     ├── ToF  VL53L8CX
     └── Audio amplifier

  Offline, at home:  NVIDIA DGX Spark ── MuJoCo/mjlab training ──► Isaac Sim check ──► ONNX ──► Merlin
```

More detail: [Hardware](docs/hardware.md).

## Technical

Training stack, teacher-student method, evaluation gates, contact-force study and real-robot safety tests: [Technical](docs/technical.md). Highlights include the servo-delay finding (+40 ms breaks the walk — compensation required before real walking), contact-force spikes and how softer contact tamed them, stereo-depth accuracy, and why ToF and stereo vision cover each other's blind spots.

## Why a duck? Why Singapore?

Hobby robotics should be easy to build in Southeast Asia. Merlin is the start — later, more animals, more bots, more embodied AI. A duck keeps us honest: nobody expects a duck to be perfect, so every wobbly step is progress you can see. And building in public from Singapore means other families, students, and hobbyists here can watch a physical-AI project grow from nothing — mistakes included — and think: *we could build one too.*

## Follow the journey

- ▶️ **YouTube:** [@merli.ailabs](https://www.youtube.com/@merli.ailabs) — walks, falls, dances, and build updates
- 📸 **Instagram:** [@merli.ailabs](https://www.instagram.com/merli.ailabs/) — photos and short clips from the lab (and the living room)

Simulation clips are labelled as simulation. When real hardware moves, you will know — it will probably fall over first, and we will post that too.

## Credit

*Merlin is a hobby project by Merli Labs, Singapore. Built with credit to Microduck (Pollen Robotics) and Kryakva, CC BY-NC-SA 4.0. See [NOTICE](NOTICE).*

Merlin stands on the shoulders of the open robotics community — especially Microduck by Pollen Robotics and the Kryakva project, whose shared work made a duck like this imaginable for a small team. Thank you. Where their material is used, it is credited and licensed as above; this showcase repo does not include their CAD. Our own text, photos, and videos are all rights reserved unless stated otherwise.
