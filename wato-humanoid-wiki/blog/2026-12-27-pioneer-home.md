---
slug: pioneer-home
title: "Pioneer Home: Scan a Room with an iPhone, Put Pioneer in It"
authors: [allen]
tags: [software, controls]
image: /img/humanoid/pioneer-home/goto-poster.jpg
---

**Goal:** film a room with an ordinary iPhone, and get back a copy of it that Pioneer can find itself in, walk around in and bump into. The result is two apps. **Pioneer Home** on the iPhone does the scanning, and **Pioneer Studio** on a Mac builds the room. Then you can type "the treadmill" and watch Pioneer walk to it.

![](/img/humanoid/pioneer-home/demo.mp4 "poster=/img/humanoid/pioneer-home/demo-poster.jpg")

*The whole thing in under two minutes (with music). Two real rooms, scanned with an iPhone 17. The phone clips are screen recordings, and Pioneer is simulated.*

{/* truncate */}

## Why build this

A robot that works in a home first needs to know the home: where the floor is, what is in the way, and where it is standing right now. Robots usually learn that by driving around with depth cameras and LiDAR. Pioneer is still being built, but most of us already carry a good camera with motion tracking in our pocket.

So the phone does the first walk instead of the robot. That gives us real rooms to test in today, and a map that is ready for Pioneer later.

| Part | What we use |
| --- | --- |
| Phone | A base iPhone 17, which has no LiDAR. Pro models also record depth |
| Computer | A Mac with Apple silicon (ours is an M4 Pro). No NVIDIA GPU needed |
| Input | One slow walk around the room, a minute or two |
| Output | 3D model, floor map, photo-real view, physics room |
| Robot | Pioneer, or any humanoid with a URDF |

**Links:** [Code](https://github.com/allenabraham106/3D-reconstruction-by-iphone) · [Docs page](/software/pioneer-home)

## How it fits together

![Diagram: the iPhone scan goes to the Mac, which builds a 3D map. From the map come a place memory, a photo view, a floor map and a physics room. The place memory and photo view are used by Follow me; the floor map and physics room are used by Go to and pushing furniture](/img/humanoid/pioneer-home/pipeline.svg)
*Figure 1: One scan becomes four things, and each one answers a different question for the robot.*

The rest of this post goes through it from left to right.

## 1. Walk the room

You open Pioneer Home, press record and walk around slowly. The app saves photos as you go. With each photo it saves where the phone was, which comes from **ARKit**, the motion tracking built into iOS.

ARKit matters because a photo alone has no size: a dollhouse and a real house can look the same. ARKit knows how far the phone really moved, so the finished map is in real metres, with the floor level.

![Four app screens: Home shows whether Pioneer knows where it is; the scanning screen has pace and detail meters; Map shows Pioneer in the scanned room; Scans lists what is saved](/img/humanoid/pioneer-home/app-screens.webp)
*Figure 2: Home, scanning, map and saved scans. These are design mockups with a made-up room; the real app is in the video in section 4.*

The scanning screen coaches you, because a bad walk cannot be fixed later. It tells you when you are going too fast, when there is too little detail in view, and when you have come back to where you started.

## 2. Turn photos into a map

The phone sends the scan over Wi-Fi, and Pioneer Studio takes over:

1. **Where was each photo taken?** The same corner of a table shows up in many photos. Matching those points across photos pins down every camera position. This is **structure from motion** (we use [COLMAP](https://colmap.github.io/)), and it starts from ARKit's positions.
2. **How far away is everything?** Two photos from slightly different spots work like a pair of eyes. For every pixel the Mac tries many distances and keeps the one where the photos agree (**plane-sweep stereo**).
3. **Join it up.** All those distances are averaged into one surface (**TSDF fusion**). Averaging matters: any single photo is noisy, but the noise does not line up from one photo to the next.
4. **Find the floor.** The floor becomes a grid of 5 cm squares, each one free, blocked or never seen. That is the format ROS 2 navigation already uses.

![Left: the scanned basement seen from above, with couches, a round table and a foosball table. Right: the same room as a floor map, with free floor in white, obstacles in dark blue and the walk drawn as a line](/img/humanoid/pioneer-home/scan-to-map.jpg)
*Figure 3: The basement scan and the floor map made from it. The blue line is the walk with the phone.*

A bedroom-sized scan was ready to use in about ten minutes on the M4 Pro.

### What went wrong first

- **Walking forward broke the depth.** Ordinary two-camera stereo expects sideways motion, like two eyes. In an early walk-through only 10 of 40 test photos got any depth. Plane-sweep stereo works for any motion, so we switched.
- **Windows tore the map in half.** With the phone facing a big window there is almost nothing to match, and everything after it landed 11 metres away. The pipeline now looks for sudden jumps like that, cuts there and solves again.
- **Shiny floors showed a second room underneath.** Reflections look like real objects below the floor. Anything under the floor is now thrown away.

![Two floor maps of the same apartment. Before the fix, straight lines show the walk jumping across the map; after it, the rooms and hallway line up](/img/humanoid/pioneer-home/window-fix.jpg)
*Figure 4: The same apartment walk before and after the window fix. The long straight lines on the left are the moments the map tore.*

## 3. Make it look real

The map above is good for a robot but not nice to look at. For that, the Mac also trains a **Gaussian splat**: the room as a cloud of small, soft, coloured blobs. Training nudges the blobs until the picture they make matches the photos, and then you can look from places you never filmed.

![A photo of a foosball table next to a kitchenette, beside the same view rendered from the 3D model. They look nearly the same](/img/humanoid/pioneer-home/photo-vs-model.jpg)
*Figure 5: Left, a photo from the scan. Right, the 3D model from the same spot. This photo was one of those the model learned from, so it is the model at its best.*

![](/img/humanoid/pioneer-home/fly-through.mp4 "poster=/img/humanoid/pioneer-home/fly-through-poster.jpg")

*Flying through the finished model.*

Training runs in the background on the Mac with [Brush](https://github.com/ArthurBrussee/brush), and the map can be used while it is going. The finished model is cut down to the million blobs that matter most, about 32 MB, so it runs on the phone. The weak spot is anywhere you didn't film: it goes blurry, which you can see in the view from above in the next section.

## 4. Find yourself in it

Now the useful question: *given one new photo, where am I?* The Mac answers it in three steps.

1. Find the scan photos that look most like the new one.
2. Match small details between them (**ALIKED** finds the details, **LightGlue** pairs them up).
3. We know where those details are in 3D, so there is only one place the camera could have been standing.

In the app this is **Follow me**. The phone finds itself once, ARKit tracks it from there, and Pioneer walks where you walk. Every few seconds the phone quietly checks again to cancel drift. If a check disagrees with the others, it is ignored until a second one confirms it.

![](/img/humanoid/pioneer-home/follow-me.mp4 "poster=/img/humanoid/pioneer-home/follow-me-poster.jpg width=42%")

*Screen recording from the iPhone. The small picture is the live camera, and Pioneer stands where the phone is.*

The hard part is light. A room scanned at noon looks different in the evening, and our first version, which used the classic **SIFT** features, mostly failed there. We tested both on 111 photos from a dim evening walk through an apartment that had been mapped in daylight:

| Evening photos, daytime map | Placed correctly | Typical error |
| --- | --- | --- |
| First version (SIFT) | 22 of 111 (20%) | 1.3 cm |
| Now (ALIKED + LightGlue) | **103 of 111 (93%)** | 2.1 cm |

*"Correctly" means within 25 cm and 10°. The error is the median over the photos that were placed correctly.*

The idea of matching learned features against the most relevant scan photos comes from [MERLoc](https://arxiv.org/abs/2611.34932).

## 5. Give it physics

So far Pioneer could walk through the couch. To stop that, the **Physics** button turns the scan into a room in **MuJoCo**, the simulator we also use to check our walking policies.

A scan is one big surface, like a sheet draped over everything, so the couch and the floor are the same object. To separate them, an object detector (**YOLOE**) looks for furniture in the photos, and what it finds is projected onto the 3D scan. Each piece is then cut out and gets its own shape and weight. In the basement that gave 26 separate objects.

![Left: the basement from above with each couch, table and pillow in its own colour. Right: Pioneer standing among the couches in the physics window](/img/humanoid/pioneer-home/physics-room.jpg)
*Figure 6: Left, the pieces that can move, in colour; grey stays put. Right, what the physics window looks like. It uses the rougher 3D map, not the photo view.*

![](/img/humanoid/pioneer-home/push-couch.mp4 "poster=/img/humanoid/pioneer-home/push-couch-poster.jpg")

*Pushing the couch. The couch and table move by MuJoCo physics; Pioneer's path is scripted. Rendered afterwards in the photo view.*

You can also drive Pioneer yourself with the keyboard. Walls stop it, and furniture slides or tips when it is pushed.

## 6. Tell it where to go

The newest part is a text box. Type a thing, and Pioneer walks to it:

1. **Search the photos.** The words and every region of about 150 scan photos are turned into lists of numbers that can be compared, so "treadmill" lands close to pictures of a treadmill. That is the idea behind **CLIP**; here YOLOE does it together with a small text model, MobileCLIP.
2. **Vote on a place.** Each matching region points at a spot in the 3D map. At least four photos have to agree on the spot, or the answer is "not found".
3. **Plan and walk.** Pioneer takes the shortest path that keeps clear of the furniture *as it stands now*, including anything it has already pushed.

![Three scan photos with a red box around the treadmill, and a floor map with the path from Pioneer to the treadmill](/img/humanoid/pioneer-home/goto-treadmill.jpg)
*Figure 7: "the treadmill". Three of the nine photos that agreed, and the path that was planned.*

![](/img/humanoid/pioneer-home/goto.mp4 "poster=/img/humanoid/pioneer-home/goto-poster.jpg")

*Pioneer finds "the treadmill" and then "the globe" in the scan and plans its own way there. The room is the 3D model, and the text box is drawn on top for the video.*

We tried 32 phrases in the basement:

| Phrases | Result |
| --- | --- |
| Things that are there | 17 of 20 found |
| Things that are not ("a giraffe") | 12 of 12 turned down |

The three misses were the TV (it chose a computer monitor), the wine bottles and the pool table. We also tried an apartment that the rules had not been tuned on. All five things there were found, but 2 of 14 things that were *not* there got matched to something else. So it is good at finding things, and still a little too eager to say yes.

An earlier version of this ran on our lab, with a GPU:

![](/img/humanoid/pioneer-home/goto-lab.mp4 "poster=/img/humanoid/pioneer-home/goto-lab-poster.jpg")

*"The red toolbox" in our lab, seen from a humanoid's eye height.*

## Bring your own humanoid

None of this is tied to Pioneer. Drop a **URDF**, the standard robot description file, into Pioneer Studio, and that robot takes over on the phone and in the physics room. Studio finds the hips, knees and shoulders by their names, so the new robot can walk without any animation work.

![A leg-only humanoid and Pioneer side by side, both mid-stride](/img/humanoid/pioneer-home/any-humanoid.webp "width=560")
*Figure 8: Two robots loaded from their URDFs, both walking with the same code.*

## What it can't do yet

- **It has not run on the real robot.** Everything here was tested with a phone and in simulation.
- **Pioneer doesn't balance.** Its walk is an animation on a body that slides along the floor. Our [locomotion policy](/software/locomotion) is separate and not connected yet.
- **Weights are typical values.** Every couch is 60 kg, because a photo can't weigh one. Sides you never filmed are guessed.
- **Glass and blank walls are hard.** There is nothing on them to match, so they come out with holes.
- **"Go to" knows things, not descriptions.** "The couch" works; "the left one" often doesn't.

:::tip Next steps

- Run the localization on Pioneer's own head camera, an Intel RealSense D455.
- Give the map to Pioneer's onboard SLAM as a starting point.
- Replace the animated walk with the locomotion policy.

:::

## Credits

Alex wrote the first MuJoCo scene builder that the physics room grew from. Wilson redesigned the app and built the GPU version of the pipeline.

It also stands on a lot of open work: [COLMAP](https://colmap.github.io/), [3D Gaussian Splatting](https://arxiv.org/abs/2308.04079), [ALIKED](https://arxiv.org/abs/2304.03608), [LightGlue](https://arxiv.org/abs/2306.13643), [MERLoc](https://arxiv.org/abs/2611.34932), [YOLOE](https://arxiv.org/abs/2503.07465), [MobileCLIP](https://arxiv.org/abs/2311.17049), [CoACD](https://arxiv.org/abs/2205.02961), [MuJoCo](https://mujoco.org/), [Brush](https://github.com/ArthurBrussee/brush) and [MetalSplatter](https://github.com/scier/MetalSplatter).
