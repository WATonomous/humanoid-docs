---
id: locomotion
title: Locomotion
description: Reinforcement learning locomotion for Pioneer in Isaac Lab. Walking, running and stairs, checked in MuJoCo.
slug: /software/locomotion
sidebar_position: 1
---

# Locomotion

Pioneer learns to walk with reinforcement learning (PPO) in Isaac Lab. The training setup it shares with the other RL tasks is on [Reinforcement Learning](/software/reinforcement-learning). The policy gets a velocity command (forward, sideways, turn) and outputs targets for the 12 leg joints.

:::gallery
![](/img/humanoid/videos/locomotion-walking.mp4)
![](/img/humanoid/videos/locomotion-rough-terrain.mp4)
![](/img/humanoid/videos/locomotion-stairs-height-scan.mp4)
![](/img/humanoid/videos/locomotion-snow-night.mp4)
![](/img/humanoid/videos/motion-imitation-supermimic.mp4)
:::

## Walking

The same policy setup walks two robots on flat ground:

- **Leg-only** humanoid: 12 leg joints, 32.2 kg.
- **Whole-body** humanoid: arms, hands and head, 44.7 kg. The policy still drives only the legs. The shoulders and elbows swing on the gait clock, opposite the same-side leg, and the rest of the upper body is held rigid.

A whole-body run can start from a leg-only checkpoint, since the observations and actions are the same. Left, the whole-body humanoid at 0.5 m/s in Isaac Lab. Right, the same policy in MuJoCo.

:::gallery 2
![](/img/humanoid/videos/locomotion-whole-body-walk-isaac.mp4)
![](/img/humanoid/videos/locomotion-sim2sim-mujoco.mp4)
:::

### Policy

| Parameter | Value |
| --- | --- |
| Control rate | 50 Hz |
| Observation (50) | base linear and angular velocity, projected gravity, command, joint positions and velocities, last action, gait clock (sin, cos) |
| Action (12) | joint target = default pose + 0.25 · action |
| Gait clock | 1 s cycle, stance for the first 55%, legs half a cycle apart |
| PD gains | hip flexion and knee 200, hip abduction and rotation 150, ankles 40 |

### Reward Structure

| Category | Term | Weight | Description |
| --- | --- | --- | --- |
| **Task** | Linear velocity tracking | 1.0 | exp(-error² / 0.25) of the commanded x-y velocity |
| | Yaw rate tracking | 0.5 | exp(-error² / 0.25) of the commanded yaw rate |
| | Alive | 0.15 | Per step not fallen |
| **Gait** | Contact | 0.18 | Feet whose ground contact matches the gait clock |
| | Swing height | -20 | Squared error of each airborne foot from 10 cm |
| | Foot slip | -0.2 | Squared velocity of planted feet |
| | Stance knee | -1.0 | Supporting knee away from near-straight (-0.15 rad) |
| | Feet flat | -2.0 | Tilt of planted feet |
| | Feet too close | -40 | Feet closer than 0.2 m sideways, or crossing |
| **Posture** | Base height | -10 | Error from 0.835 m |
| | Orientation | -1.0 | Base tilt |
| | Hip position | -1.0 | Hip roll and yaw angles |
| **Smoothness** | Vertical velocity, roll/pitch rate | -2.0, -0.05 | Base bouncing and rocking |
| | Joint velocity, acceleration, torque | $-10^{-3}$, $-2.5 \times 10^{-7}$, $-2 \times 10^{-6}$ | Large or jerky joint motion |
| | Action rate | -0.02 | Change of the action |
| **Limits** | Joint limits | -5.0 | Joint angles beyond 90% of their range |
| | Fall | -200 | Episode ends with the base on the ground |

For sim-to-real transfer, training randomizes friction (0.3 to 1.2), base mass (-1 to +3 kg), centre of mass (±3 cm), motor gains (×0.7 to 1.3), joint armature, start pose and pushes up to 0.8 m/s. Every PPO batch is also trained on its left-right mirror image, for an even gait. A leg-only policy trains in about 1 hour (3000 iterations).

### Sim2sim in MuJoCo

Before the robot, each policy runs in MuJoCo with the same URDF, gains, torque limits and observations, and no Isaac Lab. Mean forward speed over 10 s:

| Command | Leg-only | Whole-body |
| --- | --- | --- |
| 0.3 m/s | 0.30 | 0.29 |
| 0.5 m/s | 0.48 | 0.47 |
| 0.8 m/s | 0.74 | 0.76 |
| 0.3 m/s + turn 0.6 rad/s | 0.30 | 0.29 |
| Sideways 0.3 m/s | 0.18 | 0.20 |

Neither fell, also with random shoves every 3 s for 20 s. Sideways walking is slow because the hip can swing a leg only 10° inward.

## Running

Fine-tuning the whole-body walker for about 2000 iterations with a faster gait (0.6 s cycle, 35% stance, so both feet leave the ground between steps), bigger arm swing and 0.6 to 1.8 m/s commands gives a run. In Isaac Lab it reaches 1.20, 1.48 and 1.78 m/s at 1.2, 1.5 and 1.8 m/s commands without falling. The hips and knees sit at their 3.67 rad/s speed limit 40 to 47% of the time, so the real motors need checking before it runs on the robot.

## Uneven Ground

Three policies on generated terrain with a terrain curriculum:

- **Blind**: the walking observations only, on bumps, small boxes, slopes and 3 to 8 cm steps. It needs no terrain sensor, so it runs on the robot as is.
- **Height scan**: adds a 1.6 × 1.0 m grid of 187 terrain heights, on Isaac Lab's rough course with stairs up to 23 cm.
- **Foothold**: instead of the whole grid, a small predictor guesses where each foot lands next, and the policy sees a 7 × 7 patch of heights (5 cm cells) around each foothold.

Stair test from the same blind start, 5000 iterations each on a stair-heavy course, share of robots that climb out of a stair pit:

| Step height | Height scan | Foothold |
| --- | --- | --- |
| 8 to 10 cm | 28% | 51% |
| 10 to 13 cm | 9% | 38% |
| 13 to 15 cm | 3% | 19% |

Both walk down stairs (96 to 100%). Climbing steps above about 10 cm still needs work.

The whole-body humanoid with foothold perception on the demo course, 4× speed. The dots are the height patches the policy sees. At 7 cm stairs and 0.5 m/s it crosses all six obstacles (42 m) without falling.

![](/img/humanoid/videos/locomotion-foothold-demo-course.mp4)

## Boxing

Two Pioneers sparring in the ring, trained with reinforcement learning.

![](/img/humanoid/videos/humanoid-boxing-rl.mp4)

## Code

The tasks live in the humanoid repo under [`src/simulation/humanoid_rl_tasks/humanoid_rl_tasks/locomotion`](https://github.com/WATonomous/pioneer_humanoid/tree/main/src/simulation/humanoid_rl_tasks/humanoid_rl_tasks/locomotion). The [Pioneer walking README](https://github.com/WATonomous/pioneer_humanoid/blob/main/src/simulation/humanoid_rl_tasks/humanoid_rl_tasks/locomotion/config/pioneer/README.md) lists the task IDs, trained checkpoints and the commands to train, play and run sim2sim.
