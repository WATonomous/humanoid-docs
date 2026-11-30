---
id: index
title: Software & ML
description: Software and machine learning documentation for the WATonomous Humanoid.
---

# Software & Machine Learning

Software and machine learning for Pioneer, split by topic:

- [Arm Kinematics & IK](./arm-kinematics) — bimanual IK, the Jacobian IK controller, DH parameters and workspace
- [VR Teleoperation](./vr-teleoperation) — driving the arms in sim with Quest controllers and recording training data
- [Data Collection](./data-collection) — the light-box workspace for collecting manipulation data
- [Pioneer-1 Manipulation](./pioneer-1) — our flow-matching policy: picks the object named in the prompt, how it is built, and its results
- [PioneerNet Vision Encoder](./pioneernet) — our RGB-D vision encoder that keeps working under new lighting and in unseen rooms
- [Cloth Folding](./cloth-folding) — one Pioneer-1 policy folding pants and t-shirts, chosen by prompt
- [Reinforcement Learning](./reinforcement-learning) — in-hand manipulation RL and task environments
- [Locomotion](./locomotion) — RL walking, rough terrain, stairs, snow, motion imitation and boxing
- [Badminton](./badminton) — shuttlecock tracking on real footage and RL serve returns in sim
- [Simulation](./simulation) — fin ray finger bending, deformable object physics and hand manipulation
- [Geometric Fabrics PCA](./geometric-fabrics) — fabric-based hand control in a PCA synergy space
