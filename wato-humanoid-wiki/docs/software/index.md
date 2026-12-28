---
id: index
title: Software & ML
description: Software and machine learning documentation for the Pioneer Humanoid.
---

# Software & Machine Learning

Software and machine learning for Pioneer, split by topic:

**Manipulation**

- [Arm Kinematics & IK](/software/arm-kinematics) — bimanual IK, the Jacobian IK controller, DH parameters and workspace
- [VR Teleoperation](/software/vr-teleoperation) — driving the arms in sim with Quest controllers and recording training data
- [Data Collection](/software/data-collection) — the light-box workspace for collecting manipulation data
- [Pioneer-1 Manipulation](/software/pioneer-1) — our flow-matching policy: picks the object named in the prompt, how it is built, and its results
- [Cloth Folding](/software/cloth-folding) — one Pioneer-1 policy folding pants and t-shirts, chosen by prompt
- [Geometric Fabrics PCA](/software/geometric-fabrics) — fabric-based hand control in a PCA synergy space

**[Reinforcement Learning](/software/reinforcement-learning)** — how we train: PPO, parallel environments, sim-to-real

- [Locomotion](/software/locomotion) — walking, running, stairs, foothold perception and boxing
- [In-Hand Manipulation](/software/reinforcement-learning/in-hand-manipulation) — reorienting a cube in the Wato hand
- [Badminton](/software/badminton) — shuttlecock tracking on real footage and RL serve returns in sim

**Perception**

- [Pioneer SLAM](/software/pioneer-slam) — how Pioneer will know where it is from one depth camera, tested against LiDAR and ORB-SLAM3

**Simulation**

- [Simulation](/software/simulation) — fin ray finger bending, deformable object physics and hand manipulation

**Mapping**

- [Pioneer Home](/software/pioneer-home) — scan a room with an iPhone, then walk Pioneer through it on a phone or in simulation
