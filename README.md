# KairoSim

### From Dashcam Video to Calibrated Traffic Risk Simulation

[![Live prototype](https://img.shields.io/badge/Live-Prototype-7c3aed?style=for-the-badge)](https://syeda-tamzida.github.io/KairoSim-dashcam-digital-twin/08_world_app/)
[![Demo video](https://img.shields.io/badge/Demo-Video-ef4444?style=for-the-badge)](assets/kairosim_demo.mp4)
[![Code](https://img.shields.io/badge/Code-Coming_soon-6b7280?style=for-the-badge)](#code)

**[Syeda Tamzida Akter](https://syeda-tamzida.github.io/)**
Worcester Polytechnic Institute

<p align="center">
  <a href="https://syeda-tamzida.github.io/KairoSim-dashcam-digital-twin/08_world_app/"><img src="assets/kairosim_demo_thumb.jpg" width="100%" alt="KairoSim prototype: generated video, live 3D twin, top-down map and agent panel"></a>
  <br><em>Click the picture to open the <b>live prototype</b> in your browser. Or watch the <a href="assets/kairosim_demo.mp4">demo video (1 min)</a>.</em>
</p>

## Overview

KairoSim turns one real dashcam drive into a world that can be changed and replayed. A street in Pittsburgh is rebuilt
in 3D from the video, so every car and person becomes a separate, movable object. A traffic simulator with reacting
drivers (reaction delay, distraction, road grip, yielding to pedestrians) then plays out **what-if futures**: what if the
driver looks at their phone, the road is icy, or a pedestrian crosses late? Thousands of plausible variations give the
**chance of a crash** and **which factor causes it**, for a human driver and for an automated car. Each future is finally
painted as **photoreal video** by a video model guided by the 3D twin, and a detector **checks the video against the
simulation**, because a video model can invent things.

Main findings for this scene (one Pittsburgh intersection, Argoverse 2):

- Looking away from the road for about **2.2 s or more** is enough for a rear-end crash on a dry road; it explains most of
  the crash risk (first-order share 0.59), far more than road grip or reaction time.
- Across plausible variations a human driver crashes in about **2.6 %** of cases; an automated car that knows the road
  grip in **under 0.4 %**.
- The generated videos keep **77-84 %** of road users where the simulation puts them in the image, and **74 %** within 2 m of a simulated road user on the ground map.

## News

- **2026.12** Top-down check: on the ground map, the generated videos keep 74 % of road users within 2 m of the simulation (the 3D twin render: 76 %), with no more phantom road users than the twin render itself.
- **2026.12** The live prototype is online: ten what-if futures, each as generated video, live 3D twin and top-down map.
- **2026.12** Photoreal video for all ten futures, checked against the simulation.

## What-if futures

Each clip shows the generated photoreal video (left) beside a synced top-down map of the simulation (right): the route, the four reacting road users, the real drive as a dashed ghost, and crash rings. Side-by-side 3D twin | photoreal clips are in [`assets/videos`](assets/videos).

| | | |
|:---:|:---:|:---:|
| [<img src="assets/thumbs/real.jpg" width="260">](assets/videos/paired_real.mp4)<br>**Real drive**<br>real camera, 3D twin, photoreal | [<img src="assets/thumbs/distracted.jpg" width="260">](assets/videos/paired_distracted.mp4)<br>**Driver looks away 2.6 s**<br>crash, 30 km/h | [<img src="assets/thumbs/ice.jpg" width="260">](assets/videos/paired_ice.mp4)<br>**Icy road, human driver**<br>crash, 10 km/h |
| [<img src="assets/thumbs/ice_cav.jpg" width="260">](assets/videos/paired_ice_cav.mp4)<br>**Icy road, automated car**<br>stops 3.4 m short | [<img src="assets/thumbs/rain.jpg" width="260">](assets/videos/paired_rain.mp4)<br>**Wet road, looks away 1.8 s**<br>near miss, 0.6 m | [<img src="assets/thumbs/ped_late.jpg" width="260">](assets/videos/paired_ped_late.mp4)<br>**Pedestrian 2 s late**<br>the SUV yields |
| [<img src="assets/thumbs/ped_late_noyield.jpg" width="260">](assets/videos/paired_ped_late_noyield.mp4)<br>**Pedestrian late, no yield**<br>crash, 9 km/h | [<img src="assets/thumbs/ped_very_late.jpg" width="260">](assets/videos/paired_ped_very_late.mp4)<br>**Pedestrian 4 s late**<br>crash, 10 km/h | [<img src="assets/thumbs/speeding.jpg" width="260">](assets/videos/paired_speeding.mp4)<br>**Speeding (54 km/h wanted)**<br>no collision |
| [<img src="assets/thumbs/suv_fast.jpg" width="260">](assets/videos/paired_suv_fast.mp4)<br>**White SUV 50 % faster**<br>no collision | | |

## Prototype

The [live prototype](https://syeda-tamzida.github.io/KairoSim-dashcam-digital-twin/08_world_app/) plays every future in sync as a generated video, a live
3D twin of the street (Gaussian splats in the browser), a top-down map with the route and events, and the request,
simulator call and event log. It runs in any modern browser; no installation.

## Code

Coming soon.

## Acknowledgements

Built on the [Argoverse 2](https://www.argoverse.org/) dataset, [OmniRe / drivestudio](https://github.com/ziyc/drivestudio)
for the 3D reconstruction, [NVIDIA Cosmos-Transfer2.5](https://github.com/nvidia-cosmos/cosmos-transfer2.5) for the
photoreal video and [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) for the video check. The idea of
pairing a simulation with a generative video model was inspired by
[Seoul Drive Model](https://github.com/naver-ai/seoul-drive-model).

## License

Videos, images and demo data: [CC BY-NC-SA 4.0](LICENSE), following Argoverse 2. Source code is not included.
