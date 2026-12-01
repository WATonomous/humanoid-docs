---
slug: building-pioneernet
title: "Building PioneerNet: Pioneer's Own Vision Encoder"
authors: [allen]
tags: [software, imitation-learning]
---

**Goal:** a vision encoder for our manipulation policies that keeps working when the scene changes: new lighting, shadows, clutter, or a room the robot has never been in. Off-the-shelf DINOv3, the encoder in [Pioneer-1](/software/pioneer-1), succeeds in 77% of peg insertions in the scene it was trained in and **0%** in four rooms it never saw. This post is how we got to [PioneerNet](/software/pioneernet), which gets 61% in those rooms, and the versions that didn't make it.

![](/img/humanoid/pioneernet/pioneernet-vs-dinov3.mp4 "poster=/img/humanoid/pioneernet/pioneernet-vs-dinov3.jpg")

*PioneerNet (left) and DINOv3 (right) in two rooms neither was trained in, on the same layout. PioneerNet succeeds in 61% of these trials on average, so it doesn't win every one.*

{/* truncate */}

## The test

Every encoder is judged the same way: freeze it, train the same policy on top of it, and see how often the policy succeeds.

- **Task:** bimanual peg insertion on the 8-DoF arms, in MuJoCo.
- **Cameras:** a chest RGB-D camera and a wrist camera, at 256×320.
- **Policy:** an ACT-style transformer (512 wide, 4 encoder + 7 decoder layers) that learns by imitating 144 scripted demonstrations, trained for 30,000 steps. From the encoder's features and the joint angles it predicts the next 0.8 s of arm motion. Every encoder gets exactly this policy, data and training.
- **Evaluation:** 100 episodes in the training scene and 50 per changed condition, on layouts never used in training.
- **Unseen rooms:** a living room, a warehouse, an outdoor scene and a kitchen that no encoder or policy ever trained in.

![Test conditions seen by the chest camera: clean, hard shadows, clutter, sun glare, and four unseen rooms](/img/humanoid/pioneernet/pioneernet-test-scenes.jpg)

All our encoders are trained by **distillation**: a student network learns to reproduce the features of frozen "teacher" models, one for colour and one for depth, while seeing a corrupted copy of the frame the teachers see. Matching the teachers anyway teaches the student to ignore the corruption.

![Diagram of PioneerNet distillation: a simulated colour and depth frame is corrupted (lighting and colour jitter, depth noise, camera jitter, real-photo backgrounds from TUM, NYU and SUN RGB-D, colour or depth switched off) and fed to the trained student, a DINOv3 ViT-B/16 with an added depth patch embedding, whose small heads predict the teachers' features; the same frame, clean, goes to the frozen DINOv2-S and DeFM-S teachers, and the loss makes the student's predictions match the teachers' features](/img/humanoid/pioneernet/pioneernet-distillation.svg)
*The final PioneerNet recipe. Each version below changes the teachers, the corruptions or both.*

## Step 1: a small RGB-D encoder (v5)

The first version that worked was a 12M-parameter ResNet-18, distilled from DINOv2-S (colour) and DeFM-S (depth). Seeing depth made it far more robust than DINOv3 to lighting (61% vs 0%), but it scored **0%** in the unseen rooms, the same as DINOv3.

## Step 2: PioneerNet-B

PioneerNet-B was our attempt to fix that by scaling up and corrupting the scene itself:

- **Bigger student:** a DINOv3 ViT-B/16 (86M parameters) with a depth input added, the same network as Pioneer-1's encoder.
- **Bigger teachers:** DINOv3-L for colour and DeFM-L for depth.
- **Synthetic scene corruption:** in 30% of samples, random boxes and panels are placed around the table, so the encoder learns to ignore things that aren't the task.
- **More scenes:** zip-tie and drawer-stow frames alongside peg insertion.

It was the best encoder in the training scene (85%), but it barely moved the unseen rooms: **10%**, and only 13% with hard shadows. Random boxes don't look like a kitchen or a warehouse, so learning to ignore boxes didn't teach it to ignore real surroundings.

## Step 3: real indoor photos

The change that worked was to stop inventing clutter and use real rooms. In 60% of distillation samples, the background behind the robot is replaced with a real indoor photo with depth, one of 8,000 frames from the TUM, NYU and SUN RGB-D datasets, and half the time the table gets a real photo texture. The teachers still see the clean frame.

We tested this on a version without PioneerNet-B's additions, called B2a: back to small DINOv2-S and DeFM-S teachers, no synthetic boxes, no extra scenes. B2a alone scored 0.5% in the unseen rooms. Adding the real photos to it, and nothing else, gave **61%**. That is PioneerNet.

### All the encoders side by side

The encoders in the table, in the order we built them:

- **DINOv3 (off the shelf):** Meta's DINOv3 ViT-B/16, used as downloaded and colour only. It's Pioneer-1's current encoder and the starting point for our ViT-based encoders.
- **v5 (ResNet-18):** our first working encoder. A small 12M-parameter network that sees colour and depth, distilled from DINOv2-S and DeFM-S.
- **PioneerNet-B:** the scaled-up attempt from Step 2. A DINOv3 ViT-B/16 with depth, large DINOv3-L and DeFM-L teachers, and synthetic boxes and panels.
- **B2a:** the same ViT-B/16 student with small DINOv2-S and DeFM-S teachers, and no scene corruption at all. It's the baseline for the real-photo test.
- **PioneerNet:** B2a plus the real indoor photos. This is the one we adopted.

Each column is the policy's success rate, as a percentage of trials, in one test condition:

- **Clean:** the scene the policy was trained in, on new peg and hole positions.
- **Lighting:** the same scene with the lights changed.
- **Shadows:** hard shadows cast across the table.
- **Unseen rooms:** the average over the living room, warehouse, outdoor scene and kitchen.

| Encoder | Clean | Lighting | Shadows | Unseen rooms |
| --- | ---: | ---: | ---: | ---: |
| DINOv3 (off the shelf) | 77% | 0% | 2% | 0% |
| v5 (ResNet-18) | 81% | 61% | 13% | 0% |
| PioneerNet-B | 85% | 66% | 13% | 10% |
| B2a | 90% | 84% | 36% | 0.5% |
| **PioneerNet** | 87% | 83% | **75%** | **61%** |

DINOv3, v5, PioneerNet-B and PioneerNet are averaged over 3 policy seeds; B2a is a single run.

## What didn't help

Two follow-ups tried to combine the real photos with PioneerNet-B's ideas. Both are single runs.

- **v14: PioneerNet-B's recipe plus real photos** (large teachers, synthetic boxes, extra scenes): 41% in the unseen rooms and 52% under new lighting, both worse than PioneerNet.
- **v15: PioneerNet plus PioneerNet-B's synthetic boxes and extra scenes:** 27% in the unseen rooms. Adding the boxes on top of the real photos made it worse almost everywhere.

v15 is the clean comparison: the synthetic boxes hurt even with the real photos present. v14 also changes the teachers, so it doesn't show on its own whether the large teachers helped or hurt, only that the combination lost to the small-teacher recipe.

## Where PioneerNet-B still wins

PioneerNet isn't better at everything. PioneerNet-B is ahead with a wet camera lens, a changed background and recoloured objects.

| Condition | PioneerNet-B | PioneerNet | DINOv3 |
| --- | ---: | ---: | ---: |
| Wet camera lens | **65%** | 39% | 9% |
| Changed background | **44%** | 30% | 1% |
| Recoloured objects | **74%** | 68% | 1% |

We chose PioneerNet because the unseen rooms are what the real robot will face, and there the gap is 61% against 10%.

## Takeaways

- **Realistic data beat invented data.** 8,000 real indoor photos did more for unseen rooms than our synthetic clutter, and the synthetic clutter hurt once the real photos were in.
- **Bigger wasn't automatically better.** The final encoder uses small DINOv2-S and DeFM-S teachers.
- **Depth carries a lot of the robustness.** Every RGB-D encoder held up under new lighting; DINOv3, which sees colour only, fell to 0%.
- **Test in scenes nobody trained on.** PioneerNet-B looked like our best encoder until we tried it in a kitchen.

## Next

A teammate has already swapped PioneerNet into [Pioneer-1](/software/pioneer-1), our manipulation policy, in place of its stock DINOv3 encoder, and trained it on two other tasks: cube pick-and-place and drawer stow. With PioneerNet it learned faster and finished more drawer-stow tasks (60% vs 38%); the numbers are on the [PioneerNet page](/software/pioneernet). We're now running the same robustness tests on drawer stow, a task PioneerNet never saw in training, and the plan is to make PioneerNet Pioneer-1's default vision encoder.

**Links:** [PioneerNet docs](/software/pioneernet) · [Weights on Hugging Face](https://huggingface.co/spiffy106/pioneernet) · [Code](https://github.com/WATonomous/pioneer_humanoid/pull/624)
