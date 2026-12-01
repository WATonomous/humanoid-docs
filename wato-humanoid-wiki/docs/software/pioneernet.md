---
title: PioneerNet Vision Encoder
description: PioneerNet, our RGB-D vision encoder. It keeps working under new lighting and in rooms it never saw, where off-the-shelf DINOv3 fails.
sidebar_position: 2.75
---

# PioneerNet Vision Encoder

**PioneerNet** is our own vision encoder: the part of a policy that turns camera images into features. It sees colour **and depth**, and it is built to keep working when the scene changes: new lighting, shadows, clutter, or a room it has never seen. Off-the-shelf encoders like DINOv3, which [Pioneer-1](./pioneer-1) uses today, fall apart in those conditions.

![](/img/humanoid/pioneernet/pioneernet-vs-dinov3.mp4 "poster=/img/humanoid/pioneernet/pioneernet-vs-dinov3.jpg")

*Two rooms neither encoder was trained in. With PioneerNet the policy inserts the peg; with DINOv3 it never grasps it. Same layout and policy setup, frozen encoders. PioneerNet succeeds in 61% of these trials on average, so it doesn't win every one.*

PioneerNet is a DINOv3 ViT-B/16 (86M parameters), the same network as Pioneer-1's encoder. It reads 256×320 frames and is used **frozen**.

## How it is trained

PioneerNet is trained by **distillation**: it learns to reproduce the features of two frozen "teacher" models.

![Diagram of PioneerNet distillation: a simulated colour and depth frame is corrupted (lighting and colour jitter, depth noise, camera jitter, real-photo backgrounds from TUM, NYU and SUN RGB-D, colour or depth switched off) and fed to the trained student, a DINOv3 ViT-B/16 with an added depth patch embedding, whose small heads predict the teachers' features; the same frame, clean, goes to the frozen DINOv2-S and DeFM-S teachers, and the loss makes the student's predictions match the teachers' features](/img/humanoid/pioneernet/pioneernet-distillation.svg)
*How PioneerNet is trained. The student sees a corrupted frame, the frozen teachers see the same frame clean, and the student learns to produce the teachers' features anyway.*

- **Teachers.** DINOv2-S gives the colour features and DeFM-S the depth features. Both teachers see the clean frame.
- **Corrupted inputs.** The student sees a corrupted copy of the same frame: lighting and colour changes, depth-sensor noise, camera jitter, and the colour or depth image switched off entirely. Matching the teachers anyway teaches it to ignore those changes, and to lean on depth when colour fails.
- **Real-photo backgrounds.** In 60% of samples, the background behind the robot is replaced with a real indoor photo with depth, from the TUM, NYU and SUN RGB-D datasets. The table gets a real photo texture half the time.
- **Geometry head.** A small extra head also predicts the simulator's true peg, hole and gripper positions and the task phase from the student's features. This pushes the student to keep precise positions in its features. The head is dropped after training.

The real backgrounds are what make it generalise. Without them, the same recipe succeeds in 1% of trials in new environments; with them, 61%.

## Results in simulation

Bimanual peg insertion on the 8-DoF arms. Every encoder is frozen under the same policy, and each number is the success rate averaged over 3 training seeds. "Unseen rooms" averages four environments that no encoder or policy was trained in: a room, a warehouse, an outdoor scene and a kitchen. DINOv3 is the off-the-shelf ViT-B/16 that PioneerNet starts from.

![Test conditions seen by the chest camera: clean, hard shadows, clutter, sun glare, and four unseen rooms](/img/humanoid/pioneernet/pioneernet-test-scenes.jpg)

| Condition | PioneerNet | DINOv3 |
| --- | ---: | ---: |
| Clean | **87%** | 77% |
| New lighting | **83%** | 0% |
| Recoloured objects | **68%** | 1% |
| Shadows | **75%** | 2% |
| Clutter | **72%** | 4% |
| Wet camera lens | **39%** | 9% |
| Changed background | **30%** | 1% |
| **Unseen rooms** | **61%** | 0% |

The 61% holds up on fresh test layouts that were never used to choose a model (60%). DINOv3 scores 0% in all 12 of its unseen-room runs, and often doesn't even grasp the peg.

Its weakest conditions are a wet camera lens (39%) and a changed background (30%). How we got here, including the earlier versions that didn't make it, is in the blog post [Building PioneerNet](/blog/building-pioneernet).

## Results on other tasks

PioneerNet's simulated training frames were all from peg insertion, so it was also tested on two tasks whose scenes it never saw, inside [Pioneer-1](./pioneer-1), against Pioneer-1's stock DINOv3 encoder (RGB). For both encoders the policy started from the same weights and was trained on the same data with the same settings.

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
- **Narrower than DINOv3.** Its foreground training data is a single simulated task, so it probably keeps less of DINOv3's general visual knowledge. Robustness tests on drawer stow, a task it never saw in training, are running now.

## Using it

The weights are on Hugging Face at [`spiffy106/pioneernet`](https://huggingface.co/spiffy106/pioneernet); no login is needed.

```python
from humanoid_robot_learning.vision.pioneernet import load_pioneernet

enc = load_pioneernet("hf:spiffy106/pioneernet/pioneernet.pt", device="cuda")   # frozen
cls, grid = enc.encode(rgb, depth)   # rgb (N, 3, H, W) in [0, 1]; depth (N, H, W) in metres
# cls: (N, 768) class token; grid: (N, 768, 16, 20) patch features
```

- **Depth must be metric** (float metres, 0 = no reading). Passing `depth=None` blanks the depth input, but colour-only use hasn't been benchmarked.
- **Keep it frozen.** Fine-tuning it with a policy cost robustness in our tests.
- **The patch grid is 16×20, not square.** Code that assumes a square grid needs the real height and width.

The code, the full results and the training recipe are in [`vision/pioneernet`](https://github.com/WATonomous/pioneer_humanoid/tree/pioneernet-v13/src/robot_learning/humanoid_robot_learning/vision/pioneernet), added in [WATonomous/pioneer_humanoid#624](https://github.com/WATonomous/pioneer_humanoid/pull/624).
