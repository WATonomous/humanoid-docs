---
slug: robot-rl-history
title: "A Brief History of Robot RL"
authors: [wilson]
tags: [software, rl]
---

In 2015 a walking humanoid was a hand-built controller tuned by experts for years. By 2025 a humanoid learned to walk in a GPU simulator in an afternoon and walked out of it onto real ground. This post will talk about how reinforcement learning (RL) changes throughout the year.

{/* truncate */}

- **Before deep RL**: walking by hand-written control, from ZMP to MPC.
- **The algorithms**: DQN, then TRPO, then PPO, the algorithm almost every robot in this post is trained with.
- **GPU simulation**: thousands of robots trained in parallel on one GPU, walking in minutes.
- **Sim-to-real**: randomize the simulator, model the motors, and the policy works on hardware.
- **Teacher-student**: train with information the robot can't sense, then distill it into a policy that runs on what the robot can sense.
- **Motion imitation**: reward the policy for moving like a human or an animal, from DeepMimic to whole-body humanoid tracking.
- **The humanoid recipe**: the observations, actions, rewards and checks that nearly every humanoid walking policy now shares.
- **RL on VLAs**: RL as the last training stage of a robot foundation model.

## Before deep RL

Before RL, legged robots walked on controllers written by engineers. Early walkers like Honda's ASIMO kept the **zero moment point** (ZMP) inside their feet and walked carefully, with bent knees and flat feet. Boston Dynamics' Atlas ran parkour on **model predictive control** (MPC), which re-solves a short optimization over a simplified model of the robot many times per second. These controllers are precise and explainable, and each new robot or skill took years of expert work. RL asks a different question: what if the robot found the controller itself, from a reward?

## The algorithms: DQN to PPO (2013 to 2017)

![The RL loop. The agent, a network, sends an action to the environment, the simulator or the real world, which returns a state and a reward. That experience trains the policy in one of two ways. On-policy methods such as TRPO and PPO collect a batch with the current policy, update on it and throw it away: stable but data-hungry, which fits cheap parallel simulation. Off-policy methods such as DQN and SAC store every step in a replay buffer and train on old data from any earlier policy: fewer samples but harder to keep stable, which fits slow real-robot data](/img/humanoid/robot-rl/rl-loop-on-off-policy.svg)
*Figure 1: The RL loop, and the two ways to learn from it.*

### The basics

An agent picks an action $a$ in a state $s$, gets a reward $r$, and tries to maximize the total reward to come, discounted by $\gamma$ per step. The discount makes reward sooner worth more than reward later, so the agent learns to reach the goal as quickly as it can.

- **Value-based:** learn $Q(s, a)$, the reward to come after taking $a$ in $s$, and act by picking the action with the highest $Q$. Simple and data-efficient, but picking the best action means searching over all of them, which only works when there are a handful.
- **Policy gradient:** learn the policy $\pi_\theta(a \mid s)$ directly and push up the probability of actions that did better than expected. It handles continuous actions, such as a target for every joint, but its gradient estimates are noisy.
- **Actor-critic** combines them: a policy (the actor) chooses actions, and a learned value function (the critic) says how much better than expected each one was. PPO, SAC and almost every robot policy in this post are actor-critic.

Separately, the data can be used in two ways, as Figure 1 shows:

- **On-policy:** learn only from data the current policy collected, then throw it away. Stable, but needs a lot of fresh data. TRPO and PPO.
- **Off-policy:** keep every step in a replay buffer and learn from data any earlier policy collected. Far fewer samples, but harder to keep stable. DQN, DDPG, TD3 and SAC.

| | On-policy | Off-policy |
| --- | --- | --- |
| Value-based | SARSA | DQN |
| Actor-critic | TRPO, PPO | DDPG, TD3, SAC |

### DQN: deep RL works (2013)

- DeepMind's DQN learned Atari games from pixels with one network and one set of hyperparameters (arXiv 2013, Nature 2015).
- It is value-based. It learns $Q(s, a)$ by regressing it toward one step of reward plus the best next value:

$$
L = \left(r + \gamma \max_{a'} Q_\text{target}(s', a') - Q(s, a)\right)^2
$$

- The $\max$ over actions only works with a handful of discrete actions. A robot sends continuous joint targets to every joint, so robots needed policy gradients. The basic version weights each action's log-probability by its advantage $A_t$, how much better it did than expected:

$$
\nabla_\theta J = \mathbb{E}_t\left[\nabla_\theta \log \pi_\theta(a_t \mid s_t)\, A_t\right]
$$

### TRPO: don't step too far (2015)

Plain policy gradients are unstable. One large update can wreck a policy that took hours to learn, and the data collected with the broken policy is then useless for recovering.

- **TRPO** (Schulman et al., 2015) limits each update with a **trust region**: maximize the expected improvement, subject to the new policy staying close to the old one:

$$
\max_\theta\ \mathbb{E}_t\left[r_t A_t\right] \quad \text{subject to} \quad \mathbb{E}_t\left[\text{KL}\left(\pi_\text{old} \,\|\, \pi_\theta\right)\right] \le \delta
$$

- It works, but it is expensive. Each step computes a natural-gradient direction with conjugate gradient and Fisher-vector products, then line-searches to satisfy the constraint.
- **GAE** (2015) came from the same group. It estimates the advantage $A_t$, how much better an action was than the critic $V$ expected, by blending the one-step errors $\delta_t$ over the future with a parameter $\lambda$:

$$
\delta_t = r_t + \gamma V(s_{t+1}) - V(s_t), \qquad A_t = \sum_{l \ge 0} (\gamma\lambda)^l\, \delta_{t+l}
$$

### PPO: the trust region, made simple (2017)

PPO replaces the constraint with a clip on the objective. $r_t$ is how much more likely the new policy makes an action than the policy that collected it:

$$
L^{\text{clip}} = \mathbb{E}_t\left[\min\left(r_t A_t,\ \operatorname{clip}(r_t, 1-\epsilon, 1+\epsilon)\, A_t\right)\right], \qquad r_t = \frac{\pi_\text{new}(a_t \mid s_t)}{\pi_\text{old}(a_t \mid s_t)}
$$

![Two plots of the PPO objective against the probability ratio r. Left, positive advantage: the objective rises with r and goes flat after 1 + epsilon. Right, negative advantage: the objective is flat below 1 − epsilon and falls as r grows. The dashed unclipped r times A line continues in both](/img/humanoid/robot-rl/ppo-clip-objective.svg)
*Figure 2: The clip. Once the policy has moved an action's probability past 1 ± ε in the helpful direction, the gradient is zero.*

- With $\epsilon = 0.2$, the update can make a good action at most 20% more likely before its gradient goes flat. The `min` keeps the pessimistic side, so a bad move is always fully penalized.
- PPO won because it is first-order. Plain Adam on a simple loss, several epochs of minibatches on each batch of data, no second-order solver, and few hyperparameters to tune.
- OpenAI trained both Dota-playing OpenAI Five and the Dactyl robot hand with PPO (2018 to 2019).
- The off-policy branch grew in parallel: **DDPG** (2015) learned a Q-function for continuous actions, **TD3** (2018) fixed its overestimation with twin critics, and **SAC** (2018) added an entropy bonus for steadier exploration. They reuse old data and need fewer samples, which suits slow real robots. Once simulation became cheap, sample count stopped mattering much, and PPO's stability won.

The whole algorithm, as almost every robot in this post runs it:

```python
for iteration in range(num_iterations):
    # 1. collect: every robot runs the current policy for T steps
    for t in range(T):
        a, logp = actor.sample(obs)                  # a ~ N(mu(obs), sigma)
        next_obs, r, done = env.step(a)              # thousands of robots at once
        buffer.add(obs, a, r, done, logp, critic(obs))
        obs = next_obs

    # 2. score: advantages with GAE, returns as critic targets
    adv, returns = gae(buffer, critic(obs), gamma=0.99, lam=0.95)

    # 3. update: a few epochs of minibatches on this batch, then throw it away
    for epoch in range(5):
        for b in buffer.minibatches(4):
            ratio = exp(actor.log_prob(b.obs, b.a) - b.logp)
            actor_loss = -min(ratio * b.adv, clip(ratio, 0.8, 1.2) * b.adv).mean()
            critic_loss = ((critic(b.obs) - b.returns) ** 2).mean()
            loss = actor_loss + critic_loss - 0.01 * actor.entropy()
            adam.step(loss)
```

For the other algorithms in full, OpenAI's [Spinning Up](https://spinningup.openai.com/en/latest/user/algorithms.html) has a page each, with pseudocode.

### GRPO: PPO without a critic (2024)

PPO also became the base for RL on large language models. **GRPO** (DeepSeekMath, 2024) drops the critic, which for an LLM is a second network as big as the policy. It samples a group of $G$ answers to the same prompt, scores each one, and uses how far each score sits from the group's average as the advantage:

$$
A_i = \frac{r_i - \operatorname{mean}(r_1, \dots, r_G)}{\operatorname{std}(r_1, \dots, r_G)}
$$

The rest is PPO's clipped loss, plus a KL penalty that keeps the model close to where it started. DeepSeek-R1 (2025) learned its long reasoning this way, and GRPO-style RL is now a standard post-training step for LLM reasoning. It came back to robots too: SimpleVLA-RL, later in this post, trains a VLA with it.

## GPU simulation: walking in minutes (2021)

![Isaac Gym's pipeline on one GPU. The learning framework sends action tensors to the environment logic, which computes observations and rewards and talks to the PhysX physics engine through a tensor API. Thousands of robots train in parallel](/img/humanoid/robot-rl/isaac-gym-pipeline.png)
*Figure 3: Isaac Gym keeps physics, observations, rewards and the network on one GPU. Figure from [Makoviychuk et al., 2021](https://arxiv.org/abs/2108.10470) (CC BY 4.0).*

On-policy methods throw their data away after every update, so they need a lot of it. GPU simulation makes that data nearly free. Isaac Gym (2021) runs physics, rewards and the network on one GPU, so thousands of robots step in parallel without copying data to a CPU, and legged_gym used it to teach 4096 ANYmal robots to walk in under 4 minutes. PPO's sample inefficiency stopped mattering, and its stability won. Isaac Lab, MuJoCo Playground and mjlab all follow the same design, and our own [locomotion policies](/software/locomotion) are trained this way.

## Sim-to-real: crossing the gap (2017 to 2019)

A policy that is perfect in simulation often falls over on hardware: the motors respond differently, the friction is different, the masses are slightly off. Three ideas closed the gap.

- **Domain randomization.** Randomize the simulator every episode: masses, friction, motor strength, latency, pushes. A policy that works across many slightly different simulators treats the real world as one more. Automatic domain randomization widens the ranges by itself whenever the policy masters the current ones.
- **Better models.** Make the simulator closer to the robot with system identification: measure the real masses, friction and latency, and simulate them.
- **Learned actuators.** Motors are the hardest part to model by hand. An **actuator network** is a small MLP that predicts each motor's torque from a short history of position errors and velocities, trained on data logged from the real motors and then run inside the simulator. On ANYmal it gave a policy that ran 25% faster than the robot's previous record (Hwangbo et al., 2019).

## Teacher-student: learn with privileged information (2019 to 2022)

The robot senses only its joints and IMU, and maybe a noisy height map. The simulator knows everything: the exact terrain, the friction, the contact forces. Training is much easier with that information, but the real robot doesn't have it.

1. Train a **teacher** with RL on privileged state.
2. Train a **student** to copy the teacher's actions using only the robot's own sensors. The student gets a history of recent observations, read by a temporal convolutional network or an RNN, so it can infer what it can't see. A leg that sinks more than expected means soft ground.
3. Deploy the student.

A lighter version is the **asymmetric critic**: only the critic sees privileged state. The critic is thrown away after training, so it can see anything, and no distillation step is needed.

With this, ANYmal walked blind through mud, snow and water (Lee et al., 2020), and later fused the leg history with a noisy height map to hike a 2.2 km mountain trail faster than the signposted time for a person (Miki et al., 2022).

## Motion imitation: move like a human (2018 to 2025)

A reward for "walk forward" gives a gait, but not a natural one. Motion imitation adds a reward for matching recorded human or animal motion.

- **DeepMimic** (Peng et al., 2018): simulated characters learn flips, kicks and dances by tracking motion-capture clips with RL.
- **Imitating animals** (Peng et al., 2020): dog motion capture, retargeted to the Laikago quadruped, transferred to the real robot.
- **AMP** (Peng et al., 2021): instead of tracking one clip frame by frame, a discriminator learns what the motion dataset looks like and rewards the policy for moving in that style while it does the task.

![AMP. The policy acts in the environment. A motion prior, trained on a dataset of reference motions, scores how much the simulated state transitions look like the reference, giving a style reward. It is added to the task reward, such as reaching a target](/img/humanoid/robot-rl/amp-overview.png "width=560")
*Figure 4: AMP adds a style reward from a learned motion prior to the task reward. Figure from [Peng et al., 2021](https://arxiv.org/abs/2104.02180) (CC BY 4.0).*

From 2024, the same idea moved to **real humanoids** as **whole-body motion tracking**: retarget human motion to the robot, then train one policy to follow any of it.

The recipe is the same across the work since then (H2O, TWIST, BeyondMimic and others):

1. Retarget human motion capture onto the robot's body, so each clip becomes a sequence of target joint angles and body poses.
2. Train a tracking policy with PPO, rewarded for matching the next target frame. Usually a privileged teacher that can see future frames is distilled into a student that runs on the robot's own sensors.
3. At run time, any source of motion drives the robot: VR, a video of a person, or a higher-level policy.

**SONIC** (NVIDIA, November 2025) showed this scales like a foundation model. It trained on 100M+ frames (about 700 hours) of motion and grew the policy from 1.2M to 42M parameters, with tracking improving at each step. One policy then takes commands from VR, video or a VLA.

## The humanoid recipe (2024 to 2026)

**The policy.** An MLP of a few hundred units per layer, run at 50 Hz.

- **Observations:** only what the robot senses. Base angular velocity, the gravity direction in the body frame (from the IMU), joint positions and velocities, the last action, the velocity command, and often a gait clock, a sine and cosine that tell each leg when to step.
- **Actions:** joint position offsets from a default pose. A PD controller in each motor turns them into torque at a much higher rate, so the network never outputs torque directly.

**The reward.** A sum of a few task terms and many small penalties.

- **Task:** track the commanded forward, sideways and turning velocity, usually as $\exp(-\lVert v_\text{cmd} - v \rVert^2 / \sigma)$.
- **Gait shaping:** reward feet in the air for a set time, penalize feet sliding on the ground, keep the body upright and at height.
- **Regularizers:** penalize torque, joint acceleration and the change between consecutive actions, so the motion is smooth enough for real motors.

**Getting it onto hardware.**

1. Randomize friction, masses, motor gains and latency, and push the robot at random.
2. Give the critic privileged state (true velocity, terrain heights) that the actor doesn't see.
3. Run the policy in a second simulator (MuJoCo, Webots) before the robot.
4. For natural motion, add a term that tracks retargeted human motion capture.

The bigger systems scale the same recipe. Figure's **Helix 02** (January 2026) whole-body controller is a 10M-parameter network at 1 kHz, trained in over 200,000 parallel environments on 1,000+ hours of retargeted human motion.

## RL on top of VLAs (2024 to 2026)

The [robot learning series](/blog/vla-to-world-action-models) ended with VLAs trained by imitation, capped by their demonstrations. RL is how they get past them. The setting is different from locomotion: the policy is a large pretrained model, the reward is usually just success or failure, and much of the training happens on real robots.

The idea is the same as in locomotion: try, score, make the better actions more likely. **SimpleVLA-RL** (2025) ran online RL on a VLA in simulation with only a success reward, and the policy found a strategy no demo showed, pushing objects instead of grasping them. Physical Intelligence's **π\*₀.₆** (November 2025) used a value function to score each action as better or worse than expected and trained the VLA on that score, more than doubling throughput on its hardest tasks. [Part 2](/blog/vla-to-world-action-models) covers it in detail.

The loop has closed. RL went from replacing hand-designed controllers to fine-tuning foundation models that were themselves trained by imitation.

## What changed at each step

| Step | Key work | What was wrong before | What it added |
| --- | --- | --- | --- |
| ZMP and MPC | ASIMO, Atlas | No way to walk at all | Hand-built stability criteria and models |
| DQN | DQN, 2013 | RL didn't scale to raw sensors | Deep networks as value functions |
| TRPO | TRPO, 2015 | Policy gradients collapse after one bad step | A KL limit on each update |
| PPO | PPO, 2017 | TRPO is complex and costly | The same idea as a simple clipped loss |
| GRPO | DeepSeekMath, 2024 | A critic as big as an LLM | Advantages from a group of samples |
| GPU simulation | Isaac Gym, legged_gym, 2021 | Days on a cluster to walk | Minutes on one GPU |
| Domain randomization | Peng et al., 2018 | Policies overfit the simulator | Train across many simulators at once |
| Actuator networks | Hwangbo et al., 2019 | Real motors behave unlike simulated ones | A motor model learned from real data |
| Teacher-student | Lee et al., 2020 | Hard to learn from what the robot senses | Learn with privileged state, then distill |
| Motion imitation | DeepMimic 2018, AMP 2021 | Gaits work but look unnatural | Rewards for moving like humans or animals |
| Whole-body tracking | BeyondMimic, SONIC, 2025 | One skill per policy | One policy that follows any motion |
| The humanoid recipe | unitree_rl_gym, Booster Gym | Research code on research robots | The recipe as a product pipeline |
| RL on VLAs | SimpleVLA-RL, π\*₀.₆, 2025 | Imitation is capped by the demonstrator | Improve foundation models from their own experience |

The pattern repeats through the whole history. Each step made training easier by giving it something extra: more compute, more variety, more information during training, more human motion. Then it found a way to take that extra away at deployment, so the robot runs on what it really has. What changed in 2025 is where RL sits: under the VLA as the body controller, and on top of it as the last stage of training.

## Sources

Figures 3 and 4 are from the Isaac Gym and AMP papers below and belong to their authors. Figures 1 and 2 are ours.

- [On the zero moment point](https://en.wikipedia.org/wiki/Zero_moment_point) and [Boston Dynamics on Atlas's MPC](https://bostondynamics.com/blog/picking-up-momentum/)
- [DQN](https://arxiv.org/abs/1312.5602), [TRPO](https://arxiv.org/abs/1502.05477), [GAE](https://arxiv.org/abs/1506.02438), [PPO](https://arxiv.org/abs/1707.06347), [GRPO](https://arxiv.org/abs/2402.03300), [DeepSeek-R1](https://arxiv.org/abs/2501.12948), [DDPG](https://arxiv.org/abs/1509.02971), [TD3](https://arxiv.org/abs/1802.09477), [SAC](https://arxiv.org/abs/1801.01290), [Dactyl](https://arxiv.org/abs/1808.00177) and [OpenAI Five](https://arxiv.org/abs/1912.06680)
- [Isaac Gym](https://arxiv.org/abs/2108.10470), [Learning to Walk in Minutes](https://arxiv.org/abs/2109.11978), [Isaac Lab](https://arxiv.org/abs/2511.04831), [MuJoCo Playground](https://arxiv.org/abs/2502.08844) and [mjlab](https://arxiv.org/abs/2601.22074)
- [Peng et al., dynamics randomization](https://arxiv.org/abs/1710.06537) and [Hwangbo et al.](https://arxiv.org/abs/1901.08652)
- [Asymmetric actor-critic](https://arxiv.org/abs/1710.06542), [Lee et al.](https://arxiv.org/abs/2010.11251) and [Miki et al.](https://arxiv.org/abs/2201.08117)
- [DeepMimic](https://arxiv.org/abs/1804.02717), [Imitating Animals](https://arxiv.org/abs/2004.00784), [AMP](https://arxiv.org/abs/2104.02180), [H2O](https://arxiv.org/abs/2403.04436), [TWIST](https://arxiv.org/abs/2505.02833), [BeyondMimic](https://arxiv.org/abs/2508.08241) and [SONIC](https://arxiv.org/abs/2511.07820)
- [unitree_rl_gym](https://github.com/unitreerobotics/unitree_rl_gym), [Booster Gym](https://arxiv.org/abs/2506.15132) and [Helix 02](https://figure.ai/news/helix-02)
- [SimpleVLA-RL](https://arxiv.org/abs/2509.09674) and [π\*₀.₆](https://arxiv.org/abs/2511.14759)
