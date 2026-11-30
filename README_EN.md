# A3 / A3 Ultra Robot Models

[中文说明](./README.md)

This repository provides static model assets for the A3 humanoid robot family.

To determine which A3 model version you should use, run:

```bash
cat /agibot/info/model
```

> This repository does not include controllers, hardware drivers, launch files, or a complete ROS workspace configuration.

## Table of Contents

- [A3 / A3 Ultra Robot Models](#a3--a3-ultra-robot-models)
  - [Table of Contents](#table-of-contents)
  - [Model List](#model-list)
  - [Version Differences](#version-differences)
    - [Common Structure](#common-structure)
    - [A3](#a3)
    - [A3 Ultra (A3U)](#a3-ultra-a3u)
  - [Directory and File Descriptions](#directory-and-file-descriptions)
    - [Common Directory Structure](#common-directory-structure)
  - [Notes](#notes)
  - [License](#license)

## Model List

The repository currently contains eight model variants:

| Series | Version | Directory | Main extensions |
| --- | --- | --- | --- |
| A3 | T2.0 | `a3_t2d0/` | TA scenario URDFs and closed-loop MJCF |
| A3 | T2.5 | `a3_t2d5/` | Base URDF, MJCF, and RViz configuration |
| A3 | T3.0 | `a3_t3d0/` | Head stereo-camera model |
| A3 | P1.0 (latest) | `a3_p1d0/` | Latest base URDF, MJCF, and RViz configuration |
| A3 Ultra | T2.0 | `a3_ultra_t2d0/` | Plus, TA, and motion-planning models |
| A3 Ultra | T2.5 | `a3_ultra_t2d5/` | Motion-planning models |
| A3 Ultra | T3.0 | `a3_ultra_t3d0/` | Dexterous hands, H3U hands, and motion-planning models |
| A3 Ultra | P1.0 (latest) | `a3_ultra_p1d0/` | Latest dexterous-hand and motion-planning models |

> The file under `a3_ultra_p1d0/mjcf/` is currently named `a3_ultra_t3d0.xml`; this documentation preserves the actual filename in the repository.

## Version Differences

The following differences are based on direct comparisons of the URDF, MJCF, and mesh files in this repository. They describe the current model assets and do not constitute a complete hardware release history. The version order is `T2.0 → T2.5 → T3.0 → P1.0`, with **P1.0 being the latest version**.

### Common Structure

Without dexterous hands, each model has 31 movable joints:

- Waist: 3 degrees of freedom
- Arms: 7 degrees of freedom per side
- Legs: 6 degrees of freedom per side
- Head: 2 degrees of freedom

### A3

| Version change | Before | After | Main differences |
| --- | --- | --- | --- |
| T2.0 → T2.5 | Palm-style hands; TA and closed-loop extensions | Standard fixed hands; base models only | Restores `left/right_hand_Link`; updates body parameters and some geometry; TA and closed-loop extensions are no longer provided |
| T2.5 → T3.0 | No head stereo-camera housing | Head stereo-camera housing added | Adds `std_head_stereo_camera_Link`; the main body still has 31 movable joints, with additional parameter, path, and model-configuration updates |
| T3.0 → P1.0 (latest) | Standard fixed hands and head stereo-camera housing | Standard fixed hands and head stereo-camera housing | Keeps the same 31-joint topology; P1.0 updates the robot name and some model content |

Additional notes:

- P1.0 is the latest version after T3.0. Both versions have the same joint topology and include the head stereo-camera model, but differ in the robot name and some model content.
- The T2.0 `model_ta.urdf` and `model_ta_head.urdf` use assets under `mesh_ta/`, including racket, sword, and fist-hand models for task scenarios.
- The T2.0 `a3_t2d0_loop.xml` uses MuJoCo `equality/connect` constraints to close the left/right ankle and waist linkage mechanisms; `a3_t2d0.xml` is the simplified model.

### A3 Ultra (A3U)

A3U adds an Ultra head and additional sensor models to the A3 body, including:

- Head stereo camera
- Left, right, and rear fisheye cameras
- Mid-360
- Torso-mounted D415, D457, and Senyun devices
- MoveIt planning URDF / SRDF

| Version change | Before | After | Main differences |
| --- | --- | --- | --- |
| T2.0 → T2.5 | Fixed palms; 31 movable joints; Plus and TA extensions | Fixed palms; 31 movable joints; regular models only | Keeps the same body topology and sensor set while updating mass, inertia, joint limits, dynamics parameters, and model paths |
| T2.5 → T3.0 | `head_pitch_Link`; fixed palms; no hand cameras; 31 movable joints | `ultra_head_pitch_Link`; dual dexterous hands and hand cameras; 63 movable joints | Adds 16 movable finger joints per hand; upgrades the head-pitch, palm, finger, and hand-camera models; adds a complete H3U-hand variant |
| T3.0 → P1.0 (latest) | T3.0 directory | P1.0 directory | The base URDF and MJCF are identical; the planning files have the same structure and differ only in the robot name and resource paths |

Additional notes:

- The T2.0 `model_plus.urdf` and `model.urdf` currently have identical content; their main visible difference is in the accompanying MJCF files.
- The T3.0 `model.urdf` already includes a pair of dexterous hands.
- `model_with_h3u_hand.urdf` and `a3_ultra_t3d0_with_h3u_hand.xml` provide more complete H3U hand link, joint, collision, and actuator definitions.
- The robot name in the P1.0 base URDF and its MJCF filename still identify T3.0. If the two versions represent different hardware revisions, consult the corresponding product, mechanical, or electrical documentation.

## Directory and File Descriptions

### Common Directory Structure

Each model directory may contain:

```text
<model>/
├── meshes/    # STL mesh assets
├── urdf/      # URDF / SRDF descriptions
├── mjcf/      # MuJoCo XML models
└── rviz/      # RViz display configuration; unavailable for some variants
```

## Notes

- Model variants may differ in structure, sensors, end effectors, and joint configuration. Do not mix URDF, SRDF, MJCF, or mesh directories across variants.
- Linux filenames are case-sensitive. STL references must exactly match the actual filenames.
- If a model directory is renamed, update the corresponding `package://` mesh paths in its URDF files.
- Validate inertia, collision, and joint-limit parameters before using these models for physical control, motion planning, or dynamics simulation.

## License

This repository is licensed under the [Mulan Permissive Software License, Version 2 (Mulan PSL v2)](./LICENSE.txt). Any reproduction, use, modification, or distribution of the repository contents must comply with the license terms.
