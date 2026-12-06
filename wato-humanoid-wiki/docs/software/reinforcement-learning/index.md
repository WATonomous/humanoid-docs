---
id: index
title: Reinforcement Learning
description: How Pioneer's RL policies are trained. PPO on thousands of parallel simulated robots, then checked in a second simulator.
---

# Reinforcement Learning

We use massively parallel simulation to run reinforcement learning in IsaacLab / Mujoco to train our policies. We utilized PPO, with its actor critic network in most of our training.

Each task is defined by its reward, such as dense terms that guide the behaviour every step (track the commanded velocity, stay upright) and sparse ones for the goal (the cube reaches its target). Training balances exploration, where it tries new actions, with exploitation, where it repeats/exploit what already earns reward.

![Manipulation task setup, parallel environments](/img/humanoid/manipulation-task-setup.png "width=700")

## PPO

PPO is on-policy, which make it less sample efficient than off-policy methods like SAC. However, massively parallel simulation makes samples very cheap and solve that issue, plus PPO also has good training stability.

PPO trains two MLPs (2 or 3 hidden layers, with ELU as the activation function):

- **Actor:** the robot policy. It outputs the mean of a Gaussian over joint position targets. The standard deviation is a separate learned parameter, one per joint, and in training the actions are sampled from that Gaussian to explore.
- **Critic:** predicts the expected future reward from the current state, also called value. It is used in training only, so sometimes an **asymmetric actor-critic** is used where the critic can see privileged sim state the robot can't, like the full height map

![PPO training loop. The actor sends actions to thousands of simulated robots, which return states and rewards. The rollouts go to the critic, which scores each action as better or worse than expected. That advantage drives a clipped update of the actor, and the loop repeats a few thousand times](/img/humanoid/rl/ppo-training-loop.svg)
*Figure 1: One PPO iteration.*

The **advantage** $A_t$ says whether an action turned out better than the critic expected. GAE computes it from the rewards and the critic's values, with $\gamma = 0.99$ and $\lambda = 0.95$. The actor then makes good actions more likely and bad ones less likely, but only a little per iteration to keep training stable:

$$
L^{\text{clip}} = \mathbb{E}_t\left[\min\left(r_t A_t,\ \operatorname{clip}(r_t, 1-\epsilon, 1+\epsilon)\, A_t\right)\right], \qquad r_t = \frac{\pi_\text{new}(a_t \mid s_t)}{\pi_\text{old}(a_t \mid s_t)}
$$

$r_t$ is how much more likely the new policy makes the action than the policy that collected it. With $\epsilon = 0.2$, once $r_t$ leaves 0.8 to 1.2 in the direction the advantage pushes, the gradient stops. So no single update can change the policy too much. One bad batch can't wreck what the policy has already learned, which keeps training stable over thousands of iterations.

The critic is trained with a squared error against the observed return $R_t$, and a small entropy bonus $H$ keeps the Gaussian from narrowing too early. Both go into one loss:

$$
L = \underbrace{-L^{\text{clip}}}_{\text{actor}} + c_V \underbrace{\left(V(s_t) - R_t\right)^2}_{\text{critic}} - c_H \underbrace{H}_{\text{explore}}
$$

We use the PPO from [rsl_rl](https://github.com/leggedrobotics/rsl_rl), with Adam and an adaptive learning rate that keeps each update's KL near 0.01.

## Getting it off the simulator

- **Domain randomization.** Friction, masses, motor gains and pushes vary every episode, so the policy can't rely on one exact model of the robot.
- **Sim2sim.** A policy is run in a second simulator (MuJoCo) before the robot. If the policy is able to also work in a different physics simulator, there is a higher chance it would work in real life deployment.
- **Teacher-student.** For badminton, a teacher trained on perfect state is distilled into a student that sees only what the cameras give, then fine-tuned with PPO.

## Tasks

| Task | Simulator | Page |
| --- | --- | --- |
| Walking, running and stairs | Isaac Lab | [Locomotion](/software/locomotion) |
| Reorienting a cube in the hand | Isaac Lab | [In-Hand Manipulation](/software/reinforcement-learning/in-hand-manipulation) |
| Returning badminton serves | mjlab | [Badminton](/software/badminton) |
| Getting up after a fall | Isaac Lab | not written up yet |
| Pushing a block with both arms | Isaac Lab | not written up yet |

## Code Structure

All of it lives in [`src/simulation`](https://github.com/WATonomous/pioneer_humanoid/tree/main/src/simulation) in the humanoid repo:

```text
src/simulation/
├── humanoid_rl_tasks/humanoid_rl_tasks/   Isaac Lab tasks
│   ├── locomotion/                        one folder per task
│   │   ├── locomotion_env_cfg.py          scene, observations, actions, rewards, terminations
│   │   ├── mdp/                           custom reward and observation terms
│   │   └── config/                        per-robot configs and PPO settings
│   ├── inhand/
│   ├── getup/
│   └── push_block/
├── humanoid_rl/humanoid_rl/scripts/       train.py, play.py and distillation scripts
└── badminton/humanoid_badminton/          mjlab task: env_cfg.py, mdp.py, rl_cfg.py
```

Each Isaac Lab task is a manager-based environment: every observation, reward and termination is a term in the config file. It follows the Gymnasium API (`gym.make`, `reset`, `step`), but one environment holds thousands of robots and returns batched GPU tensors.

Inside the `simulation_isaac` container, `rl-train --task=<task id> --headless` trains a task and `rl-play` runs a checkpoint.
