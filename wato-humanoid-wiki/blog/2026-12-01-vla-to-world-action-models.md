---
slug: vla-to-world-action-models
title: "From VLAs to World Action Models · A Brief History of Robot Learning, Part 2"
authors: [wilson]
tags: [software, imitation-learning]
---

[Part 1](/blog/bc-to-vla) ended with π₀.₅: a pretrained VLM plus a flow-matching action expert, trained by imitation. It left three open questions: how to get past the demonstrator, where more data comes from, and how to make the model understand physics, not just words. This post covers what came after, up to late 2026.

{/* truncate */}

Five things happened:

- **Better recipes and new designs**: train a VLA without wrecking the VLM, run it without pausing, reason in 3D before acting, and shrink it to run on one GPU.
- **Learning past imitation**: reinforcement learning (RL) on real robots, and training on human video.
- **More reasoning on top**: a planner model above the VLA, and prompts that carry far more than one instruction.
- **World action models**: swap the VLM backbone for a video model that predicts what happens next, and read the actions off that.
- **Frontier models**: general models such as GPT-6 Astra and Claude Fable started controlling robots without robot training.

## Better recipes for the same VLA

### Knowledge insulation (May 2025)

![Knowledge insulation. A 3B VLM backbone reads images, a prompt and the robot state, and is trained with an autoregressive loss to predict language and discrete action tokens. A 300M action expert is trained with a flow-matching loss to output continuous actions; a stop-gradient blocks its gradients from reaching the backbone](/img/humanoid/robot-learning/knowledge-insulation.png)
*Figure 1: Knowledge insulation. The backbone learns from discrete tokens; the action expert's gradients are cut off from it. Figure from [Driess et al., 2025](https://arxiv.org/abs/2505.23705).*

- Bolting a fresh action expert onto a VLM has a cost: its gradients flow into the backbone and erode what the VLM knew, and training is slow.
- Physical Intelligence's fix: train the backbone on FAST action tokens and web data, and **stop the action expert's gradients** from reaching it. The loss is the sum of Part 1's two: cross-entropy on tokens for the backbone, flow-matching MSE for the expert.
- The result keeps both sides: token-speed training and language following, flow-matching speed at run time. This is the recipe behind π₀.₅.

### Real-time chunking (June 2025)

![Real-time chunking. A timeline of actions. Inference for the next chunk starts while the current chunk is still running. Actions that will run during the inference delay are frozen with full guidance weight; the weight then decays over the following actions, which the new chunk is free to change](/img/humanoid/robot-learning/rtc-diagram.svg)
*Figure 2: Real-time chunking. The next chunk is computed while the current one runs, keeping the actions that will execute in the meantime. Figure from [Black et al., 2025](https://arxiv.org/abs/2506.07339) (CC BY 4.0).*

- A flow-matching VLA takes time to produce a chunk. Waiting for it means the robot pauses at every chunk boundary; not waiting means a jerk when the new chunk disagrees with the old one.
- RTC starts the next chunk early. Actions that will run during inference are **frozen**; the rest is **inpainted** to join smoothly onto them.
- It works on any diffusion or flow policy at inference time, with no retraining, and stays smooth with over 300 ms of latency.

## Learning past imitation

### π\*₀.₆ and RECAP: RL on real robots (November 2025)

![π*0.6 architecture. The π*0.6 VLA is a SigLIP 400M plus Gemma 4B VLM with an 860M action expert. A separate value function, SigLIP 400M plus Gemma 270M, reads the same images, prompt and metadata; its advantage estimate is binarized and fed to the VLA as an extra input](/img/humanoid/robot-learning/pistar06-architecture.png)
*Figure 3: π\*₀.₆. A value function scores each action as better or worse than expected, and the VLA is conditioned on that score. Figure from [Physical Intelligence, 2025](https://arxiv.org/abs/2511.14759).*

- Imitation is capped by the demonstrator, and it never learns from the robot's own mistakes. RECAP adds RL on real robots.
- A separate **value function** (a small VLM) predicts how close the robot is to finishing. From it comes an **advantage**: was this action better than expected?
- The VLA is trained on demonstrations, its own rollouts and human corrections together, with the advantage as an input. At run time it is always told "better than expected".
- **There is no new loss.** It is the same imitation loss, with the advantage as an extra input. The RL changes the data and the conditioning, not the objective.
- On the hardest tasks it more than doubled throughput and roughly halved failures. One run made espresso for 13 hours straight. No open weights.
- The open counterpart in simulation is **SimpleVLA-RL** (September 2025): online RL with simple success rewards lifted OpenVLA-OFT on LIBERO from 17.3% to 91.7%, starting from one demonstration per task.

### Human video: EgoScale and GR00T N1.7 (2026)

![EgoScale architecture. Hand poses are extracted from egocentric human video of ironing a T-shirt and retargeted to a robot hand and arm. A pretrained VLM reads the instruction and images; a DiT action expert denoises joint angles and end-effector poses over N iterations](/img/humanoid/robot-learning/egoscale-architecture.png)
*Figure 4: EgoScale. Human hand poses are retargeted to the robot, so human video can train the same action expert. Figure from [NVIDIA, 2026](https://arxiv.org/abs/2602.16710) (CC BY 4.0).*

- Robot teleoperation is slow and expensive to collect. People wearing head cameras are not.
- **EgoScale** (February 2026) pretrains a flow VLA on 20,854 hours of egocentric human video. Hand poses are extracted and **retargeted** to the robot hand, then a short round of aligned human and robot data closes the gap.
- It reports a scaling law for dexterity: more human video, better robot hands.
- **GR00T N1.7** (April 2026, 3B, open weights) puts this into NVIDIA's open model: 20k hours of EgoScale video in pretraining, a new Cosmos-Reason2-2B backbone, and an action space shared by humans and robots.

## More reasoning on top

### Gemini Robotics 1.5 (September 2025)

![Gemini Robotics 1.5 overview. Gemini Robotics-ER 1.5 takes speech, text and images, thinks, calls tools such as search, code execution and function calls, and outputs text: 2D points, trajectories, state estimates, segmentation masks, object detections and task progress. Gemini Robotics 1.5 takes proprioception, images and a text instruction, writes thinking traces, and outputs actions for ALOHA 2, a bi-arm Franka and the Apptronik Apollo humanoid](/img/humanoid/robot-learning/gemini-robotics-15-overview.png)
*Figure 5: Gemini Robotics 1.5. A reasoning model plans and calls the VLA as a tool. Figure from [Gemini Robotics Team, 2025](https://arxiv.org/abs/2510.03342) (CC BY 4.0).*

- Two models. **Gemini Robotics-ER 1.5** is the planner: it reasons about the scene (points, trajectories, progress), can search the web, and hands steps to the VLA.
- **Gemini Robotics 1.5** is the VLA, and it **thinks before acting**: it writes the next step and a motion description in text, then outputs actions.
- **Motion Transfer** lets one checkpoint run ALOHA, a bi-arm Franka and the Apollo humanoid, with skills learned on one carrying to the others.
- Closed. ER 1.5 is available through the Gemini API; the VLA is not.

### π₀.₇: one model you can steer (April 2026)

![π0.7 prompts for two tasks. For "put food on table": camera observations, subgoal images showing the scene a few seconds ahead, subtask instructions such as "push the open button on the microwave", and metadata with quality 5 of 5 and mistake false. For "fold the shirt": observations, subgoal images and metadata with quality, speed and mistake fields](/img/humanoid/robot-learning/pi07-prompts.png)
*Figure 6: π₀.₇'s prompt: subtask text, subgoal images and metadata about the episode. Figure from [Physical Intelligence, 2026](https://arxiv.org/abs/2604.15483).*

- The prompt carries far more than the task: **subtask instructions**, **subgoal images** (what the scene should look like shortly), and **metadata** about the episode such as quality, speed and whether it contains a mistake.
- Each part is randomly dropped in training. So the model can learn from mixed-quality data, failures, corrections and human video, and at run time it is simply asked for "quality 5/5, no mistakes".
- Out of the box it matched the π\*₀.₆ RL specialists, and it can be coached through new tasks in plain language.
- About 5B parameters: a 4B VLM, a video-history encoder and an 860M action expert. No open weights.

## New VLA designs

Not every model kept π₀'s shape. Three changed the architecture itself.

### MolmoAct and MolmoAct2: reason in space first (2025 to 2026)

:::gallery 2
![MolmoAct overview. Given an image and the instruction "Put the plate in the dishwasher", MolmoAct first predicts depth perception tokens and a visual reasoning trace drawn on the image, then outputs the robot action. A user can redraw the trace to steer the robot](/img/humanoid/robot-learning/molmoact-overview.png)
![MolmoAct2 architecture. A pretrained VLA reads images, the instruction and the robot state and predicts discrete actions by next-token prediction. A flow-matching action expert turns noise into continuous actions, reading each VLA layer's keys and values through a per-layer cross-attention connection](/img/humanoid/robot-learning/molmoact2-architecture.png)
:::

*Figure 7: MolmoAct (left) reasons through depth and a drawn path before acting. MolmoAct2 (right) moves to a flow-matching action expert linked to every VLM layer. Figures from [Lee et al., 2025](https://arxiv.org/abs/2508.07917) and [Ai2, 2026](https://arxiv.org/abs/2605.02881).*

- **MolmoAct** (Ai2, August 2025, 7B) reasons in space, not text. Before any action it outputs **depth tokens** (a compressed depth map) and a **visual trace**: the planned gripper path, drawn as a few points on the image.
- The trace is editable. Redraw it and the robot follows the new path, a way to steer the policy without words.
- **MolmoAct2** (May 2026, 4B) keeps the idea but makes it optional. The base model acts directly; MolmoAct2-Think brings depth back and only recomputes the parts of the scene that changed. Actions now come from a flow-matching expert that reads **every layer** of the VLM, trained with knowledge insulation.
- Latency fell from 6.7 s to 180 ms, and it scores 97.2% on LIBERO. Weights, code and data are all open, including 720 hours of bimanual data.

### X-VLA: one prompt per robot (October 2025)

- Mixing robots in training usually means a separate input or output layer per robot. X-VLA instead gives each robot and camera setup a small set of learned **soft prompts**, and shares everything else.
- Only 0.04% of the parameters are robot-specific. A new robot is added by training a new prompt with the rest frozen.
- 0.9B parameters, flow matching, open weights. Its figures are under a no-derivatives licence, so none is shown here.

### VLA-Adapter: how small can the VLM be? (September 2025)

![VLA-Adapter architecture. A small VLM reads RGB images, the instruction and learnable ActionQuery tokens. A policy network of bridge-attention layers reads keys and values from every VLM layer; each bridge-attention block mixes cross-attention to the VLM features, through a learned ratio, cross-attention to the ActionQuery tokens, and self-attention over the actions](/img/humanoid/robot-learning/vla-adapter-architecture.png)
*Figure 8: VLA-Adapter. A 97M policy reads every layer of a 0.5B VLM through gated "bridge attention". Figure from [Wang et al., 2025](https://arxiv.org/abs/2509.09372) (CC BY 4.0).*

- A 0.5B Qwen VLM with no robot pretraining, plus a 97M policy. The question it asks is **which** VLM features reach the policy, not how big the VLM is.
- The policy reads every VLM layer, mixing in raw features through a learned gate that starts closed, plus learned "action query" tokens.
- 97.3% on LIBERO after 8 hours of training on one consumer GPU, running at 219 Hz. Open weights.

## World action models

Every model so far is built on a VLM, trained on images and text. It knows what a mug is, but not much about how a mug moves when pushed. A **world action model** (WAM) starts instead from a **video model**, which has learned how scenes change over time, and trains it to output actions as well.

- **Why video:** it learns dynamics, and it can train on video with **no action labels**: internet video, human video, other robots.
- **How they are trained:** one denoising loss, usually flow matching, over video latents and actions together. Video with no actions still trains the video part.
- **How actions come out:** generate future frames and infer the actions from them; denoise video and actions together; or use video prediction only as a training signal.
- **The cost:** video models are big and slow. NVIDIA cites a 3 to 4× slowdown versus a VLA.

The name took hold in 2026, with NVIDIA's DreamZero paper and a wave of papers with "WAM" in the title. The idea is older.

### UniPi: video as the policy (February 2023)

![UniPi. A text instruction and the first frame, tiled, go into a video diffusion model that generates a coarse video plan; temporal super-resolution fills in the frames; an inverse dynamics model turns consecutive frames into robot actions](/img/humanoid/robot-learning/unipi-overview.png "width=480")
*Figure 9: UniPi generates a video of the task, then reads off the actions. Figure from [Du et al., 2023](https://arxiv.org/abs/2302.00111) (CC BY 4.0).*

- Generate a video of the robot doing the task, conditioned on the instruction and the current frame.
- An **inverse dynamics model** then answers: what action takes frame $t$ to frame $t+1$?
- The plan lives in pixels, so the same video model works for any robot. Only the small inverse dynamics model is robot-specific.

### GR-1: pretrain on video, fine-tune for actions (December 2023)

![GR-1. Pre-training: GR-1 is trained on a large human video dataset to predict future images from language and past frames. Its weights are copied to fine-tuning, where it reads language, images and robot state and predicts both actions and future images, then is deployed on the CALVIN benchmark and a real robot](/img/humanoid/robot-learning/gr1-overview.png)
*Figure 10: GR-1. Video prediction first, then actions and future frames together. Figure from [Wu et al., 2023](https://arxiv.org/abs/2312.13139) (CC BY 4.0).*

- ByteDance pretrained a GPT-style transformer to **predict future frames** of human video, then fine-tuned it on robot data to predict actions and future frames together.
- It established video pretraining as a route to manipulation, in parallel with the VLM route. GR-2 (October 2024) scaled it up.

### Cosmos Policy: a video model, unchanged (January 2026)

![Cosmos Policy diffusion sequence. The conditioning subsequence holds the current proprioception and current wrist, left and right images as latent frames. The target subsequence holds an action chunk, future proprioception, future images and a value, each written in as a latent frame and denoised from noise together](/img/humanoid/robot-learning/cosmos-policy-sequence.jpg)
*Figure 11: Cosmos Policy writes actions, future state and value into the video model as extra frames. Figure from [Kim et al., 2026](https://arxiv.org/abs/2601.16163) (CC BY 4.0).*

- NVIDIA and Stanford took the Cosmos-Predict2 2B video model and fine-tuned it into a policy **without changing the architecture**.
- Actions, robot state and a value estimate are encoded **as if they were video frames**, then denoised alongside the predicted future images.
- 98.5% on LIBERO. Because it also predicts future states and their value, it can plan at test time: sample several action chunks and keep the best. Open weights.

### DreamZero: the name sticks (February 2026)

![DreamZero. Training: video, actions, proprioception and language are encoded to latents, noised, and denoised together by a causal joint video-action DiT with flow matching. Inference: past frames and language go in, the DiT autoregressively samples future frames and an action chunk using a KV cache, the robot executes asynchronously, and real observations replace the predicted ones](/img/humanoid/robot-learning/dreamzero-architecture.png)
*Figure 12: DreamZero denoises video and actions together in one 14B model. Figure from [NVIDIA GEAR, 2026](https://arxiv.org/abs/2602.15922) (CC BY 4.0).*

- A 14B model built on the Wan2.1 video model, generating future frames and the action chunk together, autoregressively, with flow matching.
- The paper, "World Action Models are Zero-shot Policies", reports over 2× better generalization to new tasks and environments than VLAs. Training on other robots' video, with no actions needed, helped further.
- Running it in real time took system work: 7 Hz closed-loop control. Open weights.

### Fast-WAM: do you need to imagine? (March 2026)

![Three world action model designs. A: one model denoises future video and actions jointly at training and inference. B: video is denoised first, then a separate action model reads it through a KV cache. C, Fast-WAM: video prediction is used only as a training objective; at inference a single forward pass over the current frame feeds the action model, and no future video is generated](/img/humanoid/robot-learning/fast-wam-paradigms.png)
*Figure 13: Three ways to build a WAM. Fast-WAM (C) trains with video prediction but skips it at run time. Figure from [Yuan et al., 2026](https://arxiv.org/abs/2603.16666) (CC BY 4.0).*

- The figure doubles as a map of the field: **(A)** joint video and action denoising (DreamZero, Cosmos Policy), **(B)** video first, then actions (UniPi's idea), **(C)** video only as a training signal.
- Fast-WAM found that most of the benefit comes from **training** with video prediction, which improves the representation, not from imagining the future at run time.
- So it skips video generation: 190 ms latency, over 4× faster than imagine-then-act WAMs, and competitive on LIBERO and RoboTwin. Open weights.

## Frontier models as robot policies (2026)

The last surprise came from outside robotics. General frontier models, never trained as robot policies, started scoring on robot benchmarks. They are used in three ways:

- **Direct control:** the model outputs end-effector poses from camera images. In [RoboCurve's](https://openai.robocurve.org/gpt-6-astra/) independent test on bimanual YAM arms, OpenAI's **GPT-6 Astra** (September 2026) put a block in a bowl 19 times out of 20, zero-shot; Claude Fable 5.1 managed 8.
- **Writing code:** the model calls an arm API from code and checks the cameras. On Artificial Analysis's [AA-Robotics](https://artificialanalysis.ai/articles/aa-robotics) benchmark, GPT-6 Astra scored 69.4 and Claude Fable 5.1 46.3, at about 30 minutes per task against a human's 20 seconds.
- **Supervising a VLA:** the model plans and checks, and a VLA moves the arm. This is Gemini Robotics-ER's role, now at version 2 (July 2026). NVIDIA's [Astranomy](https://research.nvidia.com/labs/srl/projects/astranomy/) tested all three modes with GPT-6 Astra on a simulated Franka: 66% direct, 75% as a coding agent, 67% supervising a VLA.

Anthropic's **Claude Fable 5.2** (November 2026) reports 64.9% on the RoboDojo simulation benchmark, against 29.8% for GPT-6 Astra, controlling a two-arm robot on tasks it was not trained for. The launch post does not say which of the three modes it used.

- **Why it matters:** these models bring what VLAs borrow from a VLM, at far larger scale, plus planning and the ability to recover from mistakes.
- **The catch is speed and cost.** A direct call takes seconds, a coding agent minutes, against a VLA's 50 Hz. Anthropic's own [comparison across labs](https://www.anthropic.com/research/claude-plays-robotics) found that most frontier models failed at low-level control and did much better supervising a VLA or writing code.
- For now they sit **above** a VLA, not in place of it. No open weights.

## The models, in order

| Model | When | Backbone | What it added | Open |
| --- | --- | --- | --- | --- |
| UniPi | Feb 2023 | video diffusion | video plan, then inverse dynamics | no |
| GR-1 | Dec 2023 | GPT-style video predictor | video pretraining for actions | yes |
| Knowledge insulation | May 2025 | VLM | stop-gradient between VLM and action expert | partial |
| Real-time chunking | Jun 2025 | any flow policy | no pauses between chunks | yes |
| MolmoAct | Aug 2025 | VLM, 7B | depth tokens and a visual trace before actions | yes |
| Gemini Robotics 1.5 | Sep 2025 | Gemini | planner model, thinking VLA | no |
| SimpleVLA-RL | Sep 2025 | OpenVLA-OFT | online RL in simulation | yes |
| VLA-Adapter | Sep 2025 | VLM, 0.5B | bridge attention into a 97M policy | yes |
| X-VLA | Oct 2025 | 0.9B transformer | a learned soft prompt per robot | yes |
| π\*₀.₆ | Nov 2025 | VLM, 4B | RL from real experience | no |
| Cosmos Policy | Jan 2026 | Cosmos-Predict2, 2B | actions as video frames | yes |
| EgoScale | Feb 2026 | VLM | 20k hours of human video | — |
| DreamZero | Feb 2026 | Wan2.1, 14B | joint video and action, named WAMs | yes |
| Fast-WAM | Mar 2026 | video DiT | video only as a training signal | yes |
| π₀.₇ | Apr 2026 | VLM, 5B total | subgoal images, metadata prompts | no |
| GR00T N1.7 | Apr 2026 | Cosmos-Reason2, 3B | human video in an open model | yes |
| MolmoAct2 | May 2026 | VLM, 4B | optional depth reasoning, per-layer action expert | yes |
| Gemini Robotics-ER 2 | Jul 2026 | Gemini | planner over any VLA | no |
| GPT-6 Astra | Sep 2026 | frontier LLM | direct poses or code, zero-shot | no |
| Claude Fable 5.2 | Nov 2026 | frontier LLM | 64.9% on RoboDojo sim | no |

## What changed at each step

| Step | What was wrong before | What it added |
| --- | --- | --- |
| Knowledge insulation | The action expert erodes the VLM | Tokens train the backbone; stop-gradient |
| Real-time chunking | Pauses or jerks at chunk boundaries | Freeze what will run, inpaint the rest |
| MolmoAct | Reasoning in text, not space | Depth tokens and an editable path |
| X-VLA | One layer per robot type | One small learned prompt per robot |
| VLA-Adapter | Big VLMs needed | A small VLM, read at every layer |
| π\*₀.₆ | Capped by the demonstrator | Value function and advantage conditioning |
| EgoScale | Robot data is scarce | Retargeted human hand video |
| Gemini Robotics 1.5 | The VLA plans and acts at once | A separate planner; think before acting |
| π₀.₇ | One instruction, clean data only | Rich prompts; learn from mixed-quality data |
| World action models | VLMs know words, not dynamics | A video backbone, trainable on action-free video |
| Fast-WAM | WAMs are slow | Skip imagining at run time |
| Frontier models | Robot models plan and recover poorly | General reasoning, used as policy, coder or supervisor |

Two years on, the action side looks settled: flow matching over chunks, in every model here. What moved is everything around it. Data now includes the robot's own experience and human video. Prompts carry plans, images and quality labels. The backbone is shifting from a model of language to a model of video. Whether WAMs replace VLAs or merge with them, as π₀.₇'s subgoal images already hint, is one open question for 2027. The other is where frontier models settle: above the policy, or as the policy once they are fast enough.

## Sources

Figures 1 to 13 are from the papers below and belong to their authors.

- [Knowledge Insulating Vision-Language-Action Models: Train Fast, Run Fast, Generalize Better](https://arxiv.org/abs/2505.23705)
- [Real-Time Execution of Action Chunking Flow Policies](https://arxiv.org/abs/2506.07339)
- [π\*₀.₆: a VLA That Learns From Experience](https://arxiv.org/abs/2511.14759) and the [Physical Intelligence blog post](https://pi.website/blog/pistar06)
- [SimpleVLA-RL: Scaling VLA Training via Reinforcement Learning](https://arxiv.org/abs/2509.09674)
- [EgoScale](https://arxiv.org/abs/2602.16710) and the [Isaac GR00T repository](https://github.com/NVIDIA/Isaac-GR00T)
- [Gemini Robotics 1.5: Pushing the Frontier of Generalist Robots with Advanced Embodied Reasoning, Thinking, and Motion Transfer](https://arxiv.org/abs/2510.03342)
- [π₀.₇](https://arxiv.org/abs/2604.15483)
- [MolmoAct: Action Reasoning Models that can Reason in Space](https://arxiv.org/abs/2508.07917) and [MolmoAct2](https://arxiv.org/abs/2605.02881)
- [X-VLA: Soft-Prompted Transformer as Scalable Cross-Embodiment Vision-Language-Action Model](https://arxiv.org/abs/2510.10274)
- [VLA-Adapter: An Effective Paradigm for Tiny-Scale Vision-Language-Action Model](https://arxiv.org/abs/2509.09372)
- [UniPi: Learning Universal Policies via Text-Guided Video Generation](https://arxiv.org/abs/2302.00111)
- [GR-1: Unleashing Large-Scale Video Generative Pre-training for Visual Robot Manipulation](https://arxiv.org/abs/2312.13139)
- [Cosmos Policy](https://arxiv.org/abs/2601.16163)
- [DreamZero: World Action Models are Zero-shot Policies](https://arxiv.org/abs/2602.15922)
- [Fast-WAM](https://arxiv.org/abs/2603.16666)
- [RoboCurve: GPT-6 Astra robot evaluation](https://openai.robocurve.org/gpt-6-astra/), [AA-Robotics](https://artificialanalysis.ai/articles/aa-robotics) and [NVIDIA Astranomy](https://research.nvidia.com/labs/srl/projects/astranomy/)
- [Claude Fable 5.2 and Mythos 5.2](https://www.anthropic.com/news/claude-fable-and-mythos-5-2) and [Claude plays robotics](https://www.anthropic.com/research/claude-plays-robotics)
- [Gemini Robotics-ER 2](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-robotics-er-2/)
- NVIDIA blog: [Pretrained to Imagine, Fine-Tuned to Act: The Rise of World Action Models](https://developer.nvidia.com/blog/pretrained-to-imagine-fine-tuned-to-act-the-rise-of-world-action-models/)
