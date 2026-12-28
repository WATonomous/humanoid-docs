---
id: pioneer-home
title: Pioneer Home
description: Scan a room with an iPhone, build it on a Mac, then walk Pioneer through it on the phone or in MuJoCo.
sidebar_position: 4.6
---

# Pioneer Home

**Pioneer Home** turns a walk around a room with an iPhone into a room Pioneer can use: a map in real metres, a photo-real 3D view, and a physics room where the furniture moves. It is two apps:

- **Pioneer Home** (iPhone) records the scan and shows Pioneer inside it.
- **Pioneer Studio** (Mac) builds the map, trains the photo view and runs the simulation.

![](/img/humanoid/pioneer-home/goto.mp4 "poster=/img/humanoid/pioneer-home/goto-poster.jpg")

*Pioneer walking to "the treadmill" and "the globe" in a scanned basement, in simulation. The text box is drawn on top for the video.*

For the story of how it works, read the blog post: [Pioneer Home: Scan a Room with an iPhone, Put Pioneer in It](/blog/pioneer-home). Code: [3D-reconstruction-by-iphone](https://github.com/allenabraham106/3D-reconstruction-by-iphone).

## What it does

| Feature | Where | What happens |
| --- | --- | --- |
| **Scan** | iPhone | Saves photos and the phone's position as you walk |
| **3D map** | Mac | Builds the mesh and a 5 cm floor map from the photos |
| **Photo view** | iPhone | The room as a Gaussian splat you can look around in |
| **Follow me** | iPhone | Pioneer walks where you walk |
| **Physics** | Mac | Opens the room in MuJoCo, with furniture that moves |
| **Go to…** | Mac | Type a thing, and Pioneer walks to it |
| **Add your humanoid** | Mac | Swaps Pioneer for any robot with a URDF |

:::gallery 1fr 2.6fr
![](/img/humanoid/pioneer-home/follow-me.mp4 "poster=/img/humanoid/pioneer-home/follow-me-poster.jpg")
![Pioneer Studio on a Mac: Pioneer on the left; on the right the address for the phone, the Send Pioneer somewhere box, and the progress of a scan](/img/humanoid/pioneer-home/studio.webp)
:::

*Left: Follow me, recorded on an iPhone. Right: Pioneer Studio building a map, shown with sample data.*

## How it works

![Diagram: the iPhone scan goes to the Mac, which builds a 3D map. From the map come a place memory, a photo view, a floor map and a physics room. The place memory and photo view are used by Follow me; the floor map and physics room are used by Go to and pushing furniture](/img/humanoid/pioneer-home/pipeline.svg)

| Step | Method |
| --- | --- |
| Camera positions | COLMAP structure from motion, starting from ARKit's positions |
| Depth and mesh | Plane-sweep stereo (LiDAR on Pro iPhones), then TSDF fusion |
| Floor map | RANSAC floor plane, 5 cm occupancy grid |
| Localization | ALIKED + LightGlue matching to scan photos, then PnP + RANSAC |
| Photo view | 3D Gaussian splatting, trained with Brush and drawn with MetalSplatter |
| Furniture | YOLOE finds it in the photos; CoACD makes the collision shapes |
| Go to… | YOLOE + MobileCLIP match words to photo regions, which vote in 3D |

## Getting started

You need a Mac with Apple silicon and Xcode 16.3 or later, an iPhone with iOS 18 or later, and both on the same Wi-Fi.

**1. Set up the Mac.** This also needs `ffmpeg` (`brew install ffmpeg`).

```bash
git clone https://github.com/allenabraham106/3D-reconstruction-by-iphone
cd 3D-reconstruction-by-iphone
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
./mac/build.sh
open "mac/Pioneer Studio.app"
```

For the photo view, also download [Brush](https://github.com/ArthurBrussee/brush/releases) and leave it in Downloads.

**2. Put the app on the iPhone.** Open `ios/PhoneScan.xcodeproj` in Xcode, pick your team, plug in the phone and press Run.

**3. Connect them.** In the app's **Robot** tab, enter the address Pioneer Studio shows at the top.

**4. Scan.** Press **Scan room**, walk, then **Send scan**. Studio shows the progress, and the map appears on the phone when it is ready. A bedroom took about ten minutes on an M4 Pro; the photo view keeps training after that.

**5. Try it.** Press **Follow me** on the phone's map, or **Physics** next to the scan in Studio. The first time, Physics downloads about 700 MB and takes a few minutes to find the furniture. Then walk Pioneer with W A S D, or type into **Send Pioneer somewhere**.

:::tip Getting a good scan

- Walk slowly, and move the phone sideways through the room instead of turning on the spot.
- Turn the lights on, and keep some floor in view.
- Finish where you started.
- Avoid mirrors, and blank walls that fill the whole picture.

:::

## What you get

Each scan is a folder, `out/<scan>/`. The files a robot needs are in `robot/`, in metres, with Z up and the floor at 0:

| File | What it is |
| --- | --- |
| `occupancy.pgm`, `occupancy.yaml` | Floor map for ROS 2 nav2 `map_server` |
| `voxels.npz` | 5 cm 3D occupancy, for collision checks |
| `mesh_metric.ply` | The 3D mesh |
| `memory.npz` | What localization matches new photos against |
| `splat.splat` | The photo view |

## Results

| Test | Result |
| --- | --- |
| Localization: evening photos, daytime map | 103 of 111 within 25 cm and 10° |
| Go to…, basement: things that are there | 17 of 20 found |
| Go to…, basement: things that are not | 12 of 12 turned down |
| Go to…, apartment it wasn't tuned on | 5 of 5 found; 12 of 14 absent turned down |

## Limitations

- Not run on the real robot yet, only with a phone and in simulation. The ROS 2 node has not been run on a live robot either.
- Pioneer's walk is an animation on a sliding body. It does not balance.
- Object weights are typical values for each kind of furniture, and unseen sides are guessed.
- Glass, mirrors and blank walls leave holes in the map.
- Scans from Pro iPhones with LiDAR have only been tested with synthetic data.
