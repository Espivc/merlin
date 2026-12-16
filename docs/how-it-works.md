# How Merlin works

Layman version: Merlin is like a baby learning to walk, but in a computer. We run hundreds of copies at once. Each copy tries, falls, and gets a score. Higher score = stayed up, walked straight, head level. After millions of tries, one brain walks well. That brain is tested with strict gates before we keep it.

- MuJoCo / mjlab: the physics playground
- RSL-RL: the learning method (PPO reinforcement learning)
- Teacher-student: a teacher with perfect information trains a student that only sees what the real robot sees
- Isaac Sim: a second physics engine to check the walk is not MuJoCo-dependent
- DGX Spark: the training computer at home
