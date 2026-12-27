---
slug: pioneer-slam
title: "Pioneer SLAM: Teaching a Humanoid to Know Where It Is"
authors: [allen]
tags: [software]
image: /img/humanoid/pioneer-slam/drive-poster.jpg
---

**Goal:** put a depth camera on Pioneer's head, let it walk through a building it has never seen, and always know where it is. No GPS, no LiDAR, no markers on the walls. We wrote our own system for this, called **Pioneer SLAM**. Pioneer can't walk through buildings yet, so we tested it on a race car that can drive through them.

![](/img/humanoid/pioneer-slam/drive.mp4 "poster=/img/humanoid/pioneer-slam/drive-poster.jpg")

*A drive through a university building, played at about 20x speed. The green line is where Pioneer SLAM thinks the camera went. The grey floor map comes from the car's LiDAR and is only there to check it.*

{/* truncate */}

## The problem

Close your eyes, walk down a hallway and turn twice. You still have a rough idea where you are, but it gets worse with every step. A robot has the same problem: it can add up its own small movements, but each one is slightly wrong, and the errors pile up.

**SLAM** (simultaneous localization and mapping) is the fix. The robot remembers what places look like, and when it sees one again, it uses that to correct itself.

A humanoid makes this harder than a car does:

- **The camera is on a head.** It turns quickly, and quick turns blur the picture.
- **The arms get in the way.** Pioneer sees its own hands moving, and that can look like the world moving.

![Pioneer standing in the lab, held up by a hoist](/img/humanoid/pioneer-full-body-lab-front.jpg "width=320")
*Pioneer in the lab. The camera will sit on its head, where both arms can pass in front of it.*

| Part | What we use |
| --- | --- |
| Camera | Intel RealSense D455: colour, plus distance per pixel |
| Extra sensor | The gyro inside the camera |
| Output | The camera's path, in metres |
| State today | Runs on recordings. Not live on the robot yet |

**Links:** [Code](https://github.com/WATonomous/pioneer_humanoid/tree/main/src/perception/slam) · [Docs page](/software/pioneer-slam)

## How it fits together

![Diagram: colour and depth, the gyro and the joint angles go into the tracker, which runs on every frame. The tracker feeds loop closure and the pose graph, which run on keyframes. Loop closure sends matching places to the pose graph, and the corrected path comes out](/img/humanoid/pioneer-slam/pipeline.svg)
*Figure 1: The tracker follows the camera from frame to frame. Loop closure and the pose graph clean up after it.*

## 1. Follow the camera

Every new picture goes through the same steps:

1. **Find points worth remembering.** Corners, edges of posters, bits of texture. A small neural network, **XFeat**, picks them and describes each one with 64 numbers.
2. **Match them** to the points in an earlier picture, called a **keyframe**. A second network, **LighterGlue**, does the pairing.
3. **Work out the motion.** The depth camera says how far away each point was, so only one camera movement explains where they all went.

![Two photos of the same desk from different spots, with green lines joining the points that were matched between them](/img/humanoid/pioneer-slam/matches.jpg)
*Figure 2: Two photos from the public TUM dataset and the points our tracker matched between them. Only some of the lines are drawn.*

Matching to one picture at a time drifts quickly. So the tracker also keeps the points from the last few keyframes, and each time it adds a keyframe it adjusts the recent ones together until they agree (**local bundle adjustment**).

When the picture blurs, the **gyro** helps. It measures turning directly, so if the camera and the gyro disagree about a turn, the tracker throws that answer away and tries again.

This made a big difference. In the drive above, the old tracker thought it was 38.2 m away from the start when it was really back there. The new one is 2.7 m off, before any correction, and most of that is height.

## 2. Ignore your own arms

A tracker assumes the world stands still. If Pioneer waves an arm in front of its camera, points on the arm move, and the tracker may believe that *it* moved.

But Pioneer knows where its arms are, because every joint reports its angle. We use the angles and the robot's 3D model to work out which pixels are arm, and ignore them.

![](/img/humanoid/pioneer-slam/arm-masking.mp4 "poster=/img/humanoid/pioneer-slam/arm-masking-poster.jpg")

*The view from Pioneer's head in simulation, in a room with plain walls. Red marks what gets ignored. The graph shows how far off the tracker is with and without the mask. This is a separate run of room 1: 19 cm on average without the mask and 2.2 cm with it.*

We tried it in simulated rooms with the head turning and the arms moving:

| Plain room, camera moving | Room 1 | Room 2 |
| --- | --- | --- |
| Arms in view, no mask | 14.8 cm | 17.1 cm |
| Arms in view, with mask | **2.2 cm** | **2.2 cm** |
| No arms at all | 3.3 cm | 2.1 cm |

*Average (RMS) position error over 10 seconds.*

It only matters when there is little else to look at. In a room full of texture, or with the camera still, the arms cost almost nothing and the mask changed nothing. Hallways are mostly plain walls, so we want it anyway.

## 3. Recognize a place

However good the tracker is, it drifts. **Loop closure** is what fixes that: noticing "I have been here before".

For every keyframe, the system looks for older ones with similar points, then checks whether the geometry really lines up. If it does, that becomes a link between then and now. A **pose graph** (built on [GTSAM](https://gtsam.org/)) then bends the whole path until the links and the tracker's motion agree as well as they can.

![](/img/humanoid/pioneer-slam/loop-closure.mp4 "poster=/img/humanoid/pioneer-slam/loop-closure-poster.jpg")

*The same drive in 3D. When the car comes back to the start, the path is corrected. Grey is the path before the correction.*

Here is the same thing in one room, where the true path is known:

![Left: two photos of the same desk, taken 32 seconds apart, with matching points joined. Right: the path from above; the corrected path stays closer to the true path than the tracker alone](/img/humanoid/pioneer-slam/room-loop.webp)
*Figure 3: Left, the same desk seen 32 seconds apart, and points our matcher joined. Right, the path from above, with and without loop closure (TUM recording fr1/room). This is a separate run from the one in the results table.*

A wrong link is worse than none, because it folds the map onto itself. Two identical hallways are enough to cause it. So a match also has to agree with the tracker, with the next keyframe, and with the other links. In a simulated building with two identical hallways, plain image matching made 4 false links and ended up 9.4 m off. With the checks there were none, and the error was 0.24 m.

## Does it work?

### Against LiDAR, in a building

The recording comes from an F1TENTH car, a small race car, driven by hand through a hallway for about six minutes. Its LiDAR gives us something to compare with.

| First 3 minutes, 177 m | Result |
| --- | --- |
| Frames tracked (whole drive) | 99.8% |
| Error against LiDAR, tracker only | 1.90 m |
| Error against LiDAR, after loop closure | **1.64 m** (0.9% of the distance) |

After three minutes the car leaves the area its LiDAR map covers, so we can't score the rest.

### Against ORB-SLAM3

[ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3) is the open-source system most people compare with. We ran both on six recordings from the [TUM RGB-D dataset](https://cvg.cit.tum.de/data/datasets/rgbd-dataset), where a motion capture system recorded the true path.

| Recording | Pioneer SLAM | ORB-SLAM3 |
| --- | --- | --- |
| Desk (fr1/desk) | 2.5 cm | **1.7 cm** |
| Two desks (fr1/desk2) | 3.6 cm | **2.6 cm** |
| Desk, slow (fr2/desk) | 2.1 cm | **1.9 cm** |
| Long office loop (fr3/long_office) | 1.4 cm | **0.9 cm** |
| Whole room (fr1/room) | 8.7 cm | 7.6 cm |
| Spinning on the spot (fr1/360) | **9.3 cm** | 20.9 cm |

*Average (RMS) distance from the true path. Pioneer SLAM: one run each. ORB-SLAM3: the middle of five runs. On fr1/room its runs went from 6.4 to 9.6 cm, so we call that a tie. Our loop closure settings were partly tuned on fr1/room, fr2/desk and fr3/long_office.*

**ORB-SLAM3 wins four of six.** It is also much faster: on a Mac's processor it needs about 11 ms per picture and we need about 236 ms. We also gave our system as long as it wanted for each picture, while ORB-SLAM3 had to keep up with the camera.

The one we win is the one that looks most like a head turning:

![Four photos from the spinning recording: a desk corner, then a window, all slightly smeared by the motion](/img/humanoid/pioneer-slam/spin.jpg)
*Figure 4: Pictures from fr1/360, 0.4 seconds apart. The camera turns about 60° per second here, which smears the picture, and each view is gone almost at once.*

It is one recording and one run, so we take it as a good sign and not as proof.

## So why not just use ORB-SLAM3?

For a desk and a laptop, you should. Having our own means we can change any part of it: mask the arms with Pioneer's joint angles, take in the gyro, or swap the matching network when a better one comes out.

## What it can't do yet

- **It has not run live on Pioneer.** Everything here is a recording or a simulation.
- **It is too slow.** With loop closure it ran at 7.4 pictures per second on the drive, on an NVIDIA L4 graphics card. The camera makes 30.
- **The arm mask is not connected to the real joints.** It also needs to know exactly where the camera sits on the head, and we haven't measured that.
- **Height drifts.** Most of the error left on the return to the start is up and down.
- **We haven't tested look-alike hallways for real**, only in simulation.

:::tip Next steps

- Move loop closure to the background, so the tracker never waits for it.
- Record walks with the D455 at head height, with known positions to check against.
- Use gravity from the IMU to stop the height drift.
- Connect the real joint angles, then run it live.

:::

## Credits

Allen built the tracker, from the features to bundle adjustment, and ran the building and ORB-SLAM3 tests. Andre built loop closure and the incremental pose graph behind it. Bhavya built the first GTSAM backend and the IMU fusion. Abbas wrote the first prototype and the structure everything sits in, Alex the first evaluation tools, and Emily the live viewer layout. Thanks to WATonomous' F1TENTH team for the recording.

It stands on a lot of open work: [XFeat](https://arxiv.org/abs/2404.19174), [LightGlue](https://arxiv.org/abs/2306.13643), [GTSAM](https://gtsam.org/), [Kornia](https://github.com/kornia/kornia) and [MuJoCo](https://mujoco.org/), with ideas from [ORB-SLAM3](https://arxiv.org/abs/2007.11898), [RTAB-Map](https://github.com/introlab/rtabmap), VINS-Fusion and Kimera. The photos in figures 2, 3 and 4 are from the [TUM RGB-D dataset](https://cvg.cit.tum.de/data/datasets/rgbd-dataset) (CC BY 4.0).
