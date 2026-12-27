---
id: pioneer-slam
title: Pioneer SLAM
description: Our visual SLAM for Pioneer. Tracks one RGB-D camera, masks the robot's own arms, closes loops, and how it compares with ORB-SLAM3.
sidebar_position: 4.4
---

# Pioneer SLAM

**Pioneer SLAM** works out where a camera is from its colour and depth pictures, and corrects itself when it recognizes a place. It is written for Pioneer's head camera, an Intel RealSense D455. Today it runs on recordings and in simulation, not live on the robot.

![](/img/humanoid/pioneer-slam/drive.mp4 "poster=/img/humanoid/pioneer-slam/drive-poster.jpg")

*A drive through a building at about 20x speed. Green is Pioneer SLAM; the grey LiDAR floor map is only there to check it.*

For the story of how it works, read the blog post: [Pioneer SLAM: Teaching a Humanoid to Know Where It Is](/blog/pioneer-slam). Code: [`src/perception/slam`](https://github.com/WATonomous/pioneer_humanoid/tree/main/src/perception/slam).

## How it works

![Diagram: colour and depth, the gyro and the joint angles go into the tracker, which runs on every frame. The tracker feeds loop closure and the pose graph, which run on keyframes. Loop closure sends matching places to the pose graph, and the corrected path comes out](/img/humanoid/pioneer-slam/pipeline.svg)

| Step | Method |
| --- | --- |
| Features | XFeat, at most 6 points per 40 px cell |
| Matching | LighterGlue, against the current keyframe |
| Pose | P3P RANSAC, refined on pixels and depth |
| Local map | Last 10 keyframes; bundle adjustment over 8 |
| Gyro (optional) | Predicts rotation, rejects poses that disagree |
| Arm mask (optional) | URDF collision boxes at the current joint angles |
| Place recognition | Bag of words over XFeat, checked with PnP |
| False-loop checks | Odometry gate, 2 in a row, pairwise consistency |
| Pose graph | GTSAM iSAM2, removes loops that do not fit |

A new keyframe is made when the camera has moved 15 cm, turned 15°, or has fewer than 100 good matches left.

![Two photos of the same desk from different spots, with green lines joining the points that were matched between them](/img/humanoid/pioneer-slam/matches.jpg)

*Matches between two frames of TUM fr1/desk. Only some are drawn.*

The core, `slam_core`, does not use ROS, so everything can be run and tested from plain Python. The ROS 2 node around it is still a placeholder.

## Arm masking

![](/img/humanoid/pioneer-slam/arm-masking.mp4 "poster=/img/humanoid/pioneer-slam/arm-masking-poster.jpg")

*Pioneer's head camera in MuJoCo, in a room with plain walls. Red is masked.*

Position error (RMS over 10 s) in two random plain rooms, with the camera moving:

| Case | Room 1 | Room 2 |
| --- | --- | --- |
| No arms in view | 3.3 cm | 2.1 cm |
| Arms, no mask | 14.8 cm | 17.1 cm |
| Arms, with mask | **2.2 cm** | **2.2 cm** |
| Mask, camera calibration off by 2° and 1 cm | 2.0 cm | 2.2 cm |
| Mask, joint angles 33 ms late | 3.3 cm | 2.5 cm |

In a richly textured room, or with the camera still, the mask makes no real difference.

## Loop closure

![](/img/humanoid/pioneer-slam/loop-closure.mp4 "poster=/img/humanoid/pioneer-slam/loop-closure-poster.jpg")

*The path is corrected when the car returns to the start. Grey is the path before.*

On six TUM sequences the detector accepted 20 loops, and 19 were within 10 cm and 5° of the truth. The other one was the right place but slightly too far off. The full comparison, including RTAB-Map, is in [loop_closure.md](https://github.com/WATonomous/pioneer_humanoid/blob/main/src/perception/slam/docs/loop_closure.md).

![Left: two photos of the same desk, taken 32 seconds apart, with matching points joined. Right: the path from above; the corrected path stays closer to the true path than the tracker alone](/img/humanoid/pioneer-slam/room-loop.webp)

*TUM fr1/room. Left: the same desk 32 seconds apart. Right: the path from above, with and without loop closure, in a separate run from the one in the results table.*

## Results

### Building drive, against LiDAR

An F1TENTH car with a RealSense D435i, driven by hand. One run on an NVIDIA L4, first 180 seconds (177 m), 2D RMS error against the car's LiDAR localization:

| Measure | Result |
| --- | --- |
| Error, tracker only | 1.90 m |
| Error, with loop closure | **1.64 m** (0.9% of the distance) |
| Frames tracked, whole drive | 10,855 of 10,881 |
| Gap on return to the start, tracker only | 2.7 m, of which 1.1 m on the floor plane |
| Speed, with loop closure | 7.4 fps |

After about 180 seconds the car leaves the area its LiDAR map covers, so the rest can't be scored. Details: [micro_f1tenth.md](https://github.com/WATonomous/pioneer_humanoid/blob/main/src/perception/slam/docs/micro_f1tenth.md).

### TUM RGB-D, against ORB-SLAM3

Trajectory error (ATE RMSE) in cm, lower is better:

| Sequence | Pioneer SLAM | ORB-SLAM3, median [range] |
| --- | --- | --- |
| fr1/desk | 2.5 | **1.7** [1.7–1.8] |
| fr1/desk2 | 3.6 | **2.6** [2.6–3.1] |
| fr2/desk | 2.1 | **1.9** [1.7–1.9] |
| fr3/long_office | 1.4 | **0.9** [0.9–1.0] |
| fr1/room | 8.7 | 7.6 [6.4–9.6] |
| fr1/360 | **9.3** | 20.9 [15.4–26.8] |

| Speed on a Mac's CPU, fr1/desk | Pioneer SLAM | ORB-SLAM3 |
| --- | --- | --- |
| Time per frame | about 236 ms | about 11 ms |
| CPU cores used | 5.5 | about 1.3 |

How to read this:

- Pioneer SLAM has one run per sequence; ORB-SLAM3 has five, in RGB-D mode with its own TUM settings.
- Pioneer SLAM was not held to real time. ORB-SLAM3 ran at camera speed.
- ORB-SLAM3's time is for tracking only, because its mapping runs in other threads.
- Pioneer SLAM lost 5 of 1,362 frames on fr1/room. ORB-SLAM3 lost none.
- Loop closure settings were partly tuned on fr1/room, fr2/desk and fr3/long_office.
- TUM has no gyro, so the gyro was off.

## Running it

You need Python 3 and about 400 MB for the test recording. A GPU helps but is not required.

```bash
git clone https://github.com/WATonomous/pioneer_humanoid
cd pioneer_humanoid/src/perception/slam
python3 -m venv .venv && source .venv/bin/activate
pip install -e './slam_core[backend,demo]' torch torchvision kornia opencv-python tqdm zstandard rosbags

mkdir -p data
curl -L https://cvg.cit.tum.de/rgbd/dataset/freiburg1/rgbd_dataset_freiburg1_desk.tgz | tar xz -C data
python slam_tools/benchmark_slam.py --data data --out data/bench --seq fr1/desk
```

This runs the tracker, loop closure and the pose graph, and writes the errors and both trajectories to `data/bench`. For your own D455 recordings (ROS 2 bags), use `slam_tools/run_offline.py` with `--bag`.

## Limitations

- Not run live on Pioneer yet, and with loop closure it is slower than the camera's 30 fps.
- The arm mask is only tested in simulation. It is not connected to the live joint angles, and the camera's position on the head still has to be measured.
- The gyro only works on recordings for now.
- Look-alike places are only tested in simulation.
- Most of the remaining drift in the building drive is height.
- There is no saved map to start from, and no dense map for navigation yet.
