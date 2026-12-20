# CLAUDE.md

Guidance for working in this repository (NASA Astrobee Robot Software, "ARS").

## What it is

Flight software, Gazebo simulator and tools of NASA's Astrobee free-flying robots on the ISS (C++,
ROS 1 Noetic / catkin, ~150 packages). The ICRA 2022 paper *AstroLoc: An Efficient and Robust Localizer
for a Free-flying Robot* (Soussan, Kumar, Coltin, Smith; DOI 10.1109/ICRA46639.2022.9811919) describes
the graph-based localizer that lives in `localization/` (its current successor, AstroLoc2, ICRA 2025, is
what HEAD contains: `graph_localizer`, `graph_vio`, `ros_graph_localizer`, `ros_graph_vio`,
`ros_pose_extrapolator`, built on the generic `graph_optimizer`/`sliding_window_graph_optimizer`,
`factor_adders`, `node_adders`, `graph_factors`, `imu_integration`, `localization_common`, GTSAM).

## Layout

- `astrobee/` launch files (`sim.launch`, `robot/MLP.launch`, `robot/LLP.launch`), Lua configs (`config/`), resources
- `localization/` AstroLoc libraries and ROS wrappers, sparse mapping, marker tracking, depth odometry, optical flow
- `gnc/` EKF-era GNC/control (`ctl`, `fam`), `mobility/` planners, choreographer, mapper
- `management/` executive (`teleop_tool` CLI), sys_monitor, fault tables; `behaviors/` dock, perch, arm
- `simulation/` Gazebo plugins (sensors, ground truth, simulated map-landmark features) and worlds
- `communications/` ff_msgs and DDS bridges; `hardware/` drivers; `scripts/` configure, tests, docker

## Build

Native: Ubuntu 20.04 + ROS Noetic + external deps (see INSTALL.md / `scripts/setup`), then
`./scripts/configure.sh -l -F -D` and `catkin build` in the workspace (`$ASTROBEE_WS`, source in `src/`).
Tests: `./scripts/run_tests.sh [package]` (wraps `catkin build --make-args tests/test` + `catkin_test_results`).

## Run

Simulator without GUI or DDS: `roslaunch astrobee sim.launch dds:=false robot:=sim_pub` (`robot:=sim_pub`
is required without DDS, otherwise sys_monitor faults on the missing comms bridges and the executive
refuses moves). Commands: `rosrun executive teleop_tool -undock`, `-move -pos "x y z" [-att "ang x y z"]`,
`-get_pose`, `-get_state`. Localization output: `/gnc/ekf` (ff_msgs/EkfState, from the pose extrapolator
fed by `graph_loc`); ground truth: `/loc/truth/pose`.

## Docker

Upstream: `scripts/docker/*.Dockerfile` + `build.sh`/`run.sh`, with prebuilt images on GHCR
(`ghcr.io/nasa/astrobee:latest[-base]-ubuntu20.04`). Replication files (untracked):

- `docker/Dockerfile.demo`: `astrobee_quick` recipe on the GHCR images (build cache from the 2025-03
  prebuilt image, incremental rebuild of this checkout with 3 jobs), Xvfb, compiled localization tests.
- `docker/demo/run_demo.bash`: (1) runs the unit tests of 13 localization packages, (2) launches the sim
  headless, undocks and does two moves, checks target reach (truth) and localization error vs. ground
  truth (`docker/demo/loc_monitor.py`), prints `[demo] RESULT: PASS|FAIL`.

```
docker build --progress=plain -f docker/Dockerfile.demo -t osrr/nasa__astrobee:demo .
docker run --rm --name osrr_astrobee --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void \
  -e ROS_MASTER_URI=http://localhost:11742 osrr/nasa__astrobee:demo
```

Notes: `description/media` is a git submodule (nasa/astrobee_media: ISS world, meshes); without it
`sim.launch` fails with "Resource not found: astrobee_iss". The Dockerfile fetches the pinned commit if
the folder is empty. The ROS apt key in the base image is expired (EXPKEYSIG F42ED6FBAB17C654); the Dockerfile disables
the ROS list for its single Ubuntu apt install. No GPU is needed (Gazebo server only; cameras render
through Xvfb/Mesa).

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/nasa__astrobee:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/nasa__astrobee:demo osrr/nasa__astrobee:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
