# Technical details

## Stack
- Training: Pollen microduck_rl (mjlab + MuJoCo Warp) with HD-1910 servo patches, RSL-RL PPO
- Versions: Python 3.12, torch 2.9.1+cu129, warp 1.12.0, mujoco_warp 3.8.1, CUDA 13.0, NVIDIA GB10 (DGX Spark, 128GB unified)
- Second engine check: Isaac Sim / PhysX — walk 255/256 up at vx 0.2 (0.191 m/s), 220/256 at vx 0.3, so walk is not MuJoCo-dependent
- Runtime: ONNX policies, ARM64 build for Radxa Zero 3W, 751 bundle tests passed

## Method
- Teacher-student: teacher with privileged state, student with onboard observations only (IMU, joint positions/velocities, command)
- Evaluation gates: fixed seeds, 64-256 parallel envs, 20s episodes, fall = tilt/height threshold, keeper only if gate PASS, no keeper overwrite
- Head-level hold: lens roll 0.79-0.88 degrees standing (was -9.9), rise 100/100/100
- Contact study: robot-24 stumble traced to 107.2N foot spike in 5ms at gait phase; softer contact k=10,000 N/m gave 256/256, spike 42.3N
- Vision: trained ball detector mAP50 0.9652, 460/462 hits, stereo depth median error 2-6mm, ToF ray hits glass at 0.63m where stereo fails

## Safety for real robot
- Jaw torque capped ~0.3 Nm runtime (stall 1.47 Nm hazard uncapped)
- Servo delay test: +40ms delay caused 60/96 falls in sim — delay compensation needed before real walk
- Battery drop tested OK, 1.5A current cap recommended
- FallSafe policy 64/64, peak force measured

## Reproducibility
- Frozen v8b body, ~990g model, mass checked before every gate
- Every keeper: ONNX + sha256 manifest + gate JSON (kept in private working repo)
- Training jobs run sequentially on one GPU
