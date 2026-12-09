---
title: PioneerNet Vision Encoder
description: PioneerNet, our RGB-D vision encoder. It keeps working under new lighting and in rooms it never saw, where off-the-shelf DINOv3 fails.
sidebar_position: 2.75
---

# PioneerNet Vision Encoder

**PioneerNet** is our own vision encoder: the part of a policy that turns camera images into features. It sees colour **and depth**, and it is built to keep working when the scene changes: new lighting, shadows, clutter, or a room it has never seen. Off-the-shelf encoders like DINOv3, which [Pioneer-1](./pioneer-1) uses today, fall apart in those conditions.

![](/img/humanoid/pioneernet/pioneernet-vs-dinov3.mp4 "poster=/img/humanoid/pioneernet/pioneernet-vs-dinov3.jpg")

*Two rooms neither encoder was trained in. With PioneerNet the policy inserts the peg; with DINOv3 it never grasps it. Same layout and policy setup, frozen encoders. PioneerNet succeeds in 68% of these trials on average, so it doesn't win every one.*

PioneerNet is a DINOv3 ViT-B/16 (86M parameters), the same network as Pioneer-1's encoder. It reads 256×320 frames and is used **frozen**.

## How it is trained

PioneerNet is trained by **distillation**: it learns to reproduce the features of two frozen "teacher" models.

![Diagram of PioneerNet distillation: a simulated colour and depth frame from peg insertion, drawer stow or zip tie is corrupted (lighting and colour jitter, depth noise, camera jitter, a real-photo background or a whole real frame from TUM, NYU and SUN RGB-D, colour or depth switched off) and fed to the trained student, a DINOv3 ViT-B/16 with an added depth patch embedding, whose small heads predict the teachers' features; the same frame, clean, goes to the frozen DINOv2-S and DeFM-S teachers, and the loss makes the student's predictions match the teachers' features](/img/humanoid/pioneernet/pioneernet-distillation.svg)
*How PioneerNet is trained. The student sees a corrupted frame, the frozen teachers see the same frame clean, and the student learns to produce the teachers' features anyway.*

- **Teachers.** DINOv2-S gives the colour features and DeFM-S the depth features. Both teachers see the clean frame.
- **Corrupted inputs.** The student sees a corrupted copy of the same frame: lighting and colour changes, depth-sensor noise, camera jitter, and the colour or depth image switched off entirely. Matching the teachers anyway teaches it to ignore those changes, and to lean on depth when colour fails.
- **Real-photo backgrounds.** In 60% of samples, the background behind the robot is replaced with a real indoor photo with depth, from the TUM, NYU and SUN RGB-D datasets. The table gets a real photo texture half the time.
- **Three tasks, plus real scenes.** The simulated frames come from three tasks: peg insertion, drawer stow and zip tie. A quarter of every training batch is a whole real indoor RGB-D frame instead, which gets only the lighting, colour and sensor corruptions, so the student also learns to match the teachers on real scenes.
- **Geometry head.** A small extra head also predicts the simulator's true peg, hole and gripper positions and the task phase from the student's features. This pushes the student to keep precise positions in its features. The head is dropped after training.

**Training data.** Each simulated frame has a chest-camera and a wrist-camera image.

| Source | Frames |
| --- | ---: |
| Peg insertion (sim, 144 layouts) | 28,020 |
| Drawer stow (sim, 133 layouts) | 15,229 |
| Zip tie (sim, 160 layouts) | 8,530 |
| TUM RGB-D (real) | 1,829 |
| NYU Depth v2 (real) | 4,302 |
| SUN RGB-D (real) | 1,869 |

Peg insertion's layouts are recorded twice, clean and with the cameras slightly moved. The real frames are offices, desks, kitchens, living rooms and bedrooms; the 8,000 are drawn in proportion from the 44,245 we converted, and used both as swapped-in backgrounds and as whole training frames.

The real backgrounds are what make it generalise: without them, an earlier single-task version succeeded in 1% of trials in unseen rooms, and with them in 61%. Adding the other two tasks and the whole real frames, and training twice as long (40,000 steps), took that to 68% and made it work on drawer stow as well.

## Results in simulation

Two bimanual tasks on the 8-DoF arms. Every encoder is frozen under the same policy, and each number is the success rate averaged over 3 training seeds. Test layouts are never used in training (the demos use other layouts). "Unseen rooms" averages four environments that no encoder or policy was trained in: a room, a warehouse, an outdoor scene and a kitchen. They are simulated scenes, separate from the real photos used in training. DINOv3 is the off-the-shelf ViT-B/16 that PioneerNet starts from.

| Trials per encoder | Peg | Drawer |
| --- | ---: | ---: |
| Clean scene | 300 | 150 |
| Each changed condition | 150 | 90 |
| Each unseen room | 150 | 90 |
| All four unseen rooms | 600 | 360 |

That is 100 (peg) or 50 (drawer) clean episodes and 50 or 30 per condition, for each of the 3 runs.

![Test conditions seen by the chest camera: clean, hard shadows, clutter, sun glare, and four unseen rooms](/img/humanoid/pioneernet/pioneernet-test-scenes.jpg)

**Peg insertion.**

| Condition | PioneerNet | DINOv3 |
| --- | ---: | ---: |
| Clean | **84%** | 77% |
| New lighting | **79%** | 0% |
| Recoloured objects | **73%** | 1% |
| Shadows | **59%** | 2% |
| Clutter | **68%** | 4% |
| Wet camera lens | **53%** | 9% |
| Changed background | **40%** | 1% |
| **Unseen rooms** | **68%** | 0% |

DINOv3 scores 0% in all 12 of its unseen-room runs, and often doesn't even grasp the peg.

**Drawer stow** (put three blocks in a drawer and close it).

| Condition | PioneerNet | DINOv3 |
| --- | ---: | ---: |
| Clean | **54%** | 50% |
| New lighting | **50%** | 0% |
| Recoloured objects | **63%** | 0% |
| Fog | **53%** | 0% |
| Sun glare | **44%** | 0% |
| Wet camera lens | **27%** | 0% |
| Clutter | **21%** | 0% |
| Changed background | **11%** | 0% |
| Shadows | **8%** | 0% |
| **Unseen rooms** | **8%** | 0% |

On drawer stow the two encoders are level in the clean scene, but DINOv3 completes the task in none of the changed conditions, across all three runs.

How we got here, including the earlier versions that didn't make it, is in the blog post [Building PioneerNet](/blog/building-pioneernet).

## Results on other tasks

An earlier version of PioneerNet, distilled on peg insertion only, was also tested inside [Pioneer-1](./pioneer-1) on two tasks whose scenes it never saw, against Pioneer-1's stock DINOv3 encoder (RGB). For both encoders the policy started from the same weights and was trained on the same data with the same settings.

**Cube pick-and-place.** PioneerNet learns faster; both end up close with enough training.

| Milestone | PioneerNet | DINOv3 |
| --- | ---: | ---: |
| 12 reference starts after 5,120 updates | **11/12** | 6/12 |
| Same starts after 6,144 updates | **12/12** | 8/12 |
| 24 new starts after 6,144 updates | **23/24** | 21/24 |

**Drawer stow** (supervised fine-tuning before RL):

| Stage | PioneerNet | DINOv3 |
| --- | ---: | ---: |
| Open the drawer | 49/50 | 50/50 |
| Place the first block | **41/50** | 35/50 |
| Place the second block | **30/50** | 20/50 |
| **Complete the task** | **30/50 (60%)** | 19/50 (38%) |

:::note
These are single training runs, and they compare PioneerNet with depth against DINOv3 without depth, so part of the gain may come from depth itself.
:::

## Limitations

PioneerNet trades generality for robustness on this robot's tabletop tasks.

- **Built for tabletop manipulation.** It learns to describe everything that isn't the robot, the table or the objects on it the same way, whatever is really there. Tasks whose target is off the table, such as a shelf, a cabinet or a door, would need those objects included in distillation.
- **Simulation only so far.** The robot, objects and depth it was trained on are simulated; only the backgrounds are real photos. It hasn't been tested on the real robot or a real D455 depth stream.
- **Hard shadows.** Its weakest common condition: 59% on peg insertion, 8% on drawer stow. Drawer stow in unseen rooms also mostly fails (8%).
- **New tasks belong in distillation.** On drawer stow, the single-task version reached only 18% in the clean scene, against DINOv3's 50%; adding drawer stow to distillation brought PioneerNet to 54%. A new task should be added to the distillation data rather than relied on to transfer.

## Using it

The weights are on Hugging Face at [`spiffy106/pioneernet`](https://huggingface.co/spiffy106/pioneernet); no login is needed.

```python
from humanoid_robot_learning.vision.pioneernet import load_pioneernet

enc = load_pioneernet("hf:spiffy106/pioneernet/pioneernet_v18.pt", device="cuda")   # frozen
cls, grid = enc.encode(rgb, depth)   # rgb (N, 3, H, W) in [0, 1]; depth (N, H, W) in metres
# cls: (N, 768) class token; grid: (N, 768, 16, 20) patch features
```

- **Depth must be metric** (float metres, 0 = no reading). Passing `depth=None` blanks the depth input, but colour-only use hasn't been benchmarked.
- **Keep it frozen.** Fine-tuning it with a policy cost robustness in our tests.
- **The patch grid is 16×20, not square.** Code that assumes a square grid needs the real height and width.

The code, the full results and the training recipe are in [`vision/pioneernet`](https://github.com/WATonomous/pioneer_humanoid/tree/pioneernet-v13/src/robot_learning/humanoid_robot_learning/vision/pioneernet), added in [WATonomous/pioneer_humanoid#624](https://github.com/WATonomous/pioneer_humanoid/pull/624).
