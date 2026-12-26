# VIO systems survey for the EuRoC benchmark

Surveyed 2026-12-26. Web research only: **nothing here has been built or run.** Commands are read from repos and docs, untested. Items marked *(unchecked)* were recalled or inferred, not confirmed in a primary source.

## Setup

- **Machine:** Ubuntu 24.04, GCC 13.3, CMake 3.28, 20 cores, 31 GB RAM, RTX 3080 10 GB. No ROS. Docker 27. Default Python is 3.10.
- **Data:** `/home/eduardo/Downloads/MH_01_easy` and `/home/eduardo/Downloads/V1_02_medium`, in ASL folder format (`mav0/cam0`, `cam1`, `imu0`, `state_groundtruth_estimate0`), not rosbags.
- **Scope:** six pure VIO systems. Full SLAM systems (ORB-SLAM3 and similar) are deferred.

## Recommended integration order

| Order | System | Estimator | Front end | Reads ASL | ROS | Licence | Last commit | Main friction |
|---|---|---|---|---|---|---|---|---|
| 1 | Basalt | Sliding-window BA, square-root marginalisation | Patch optical flow | Yes | None | BSD-3 | 2026-03 | Uses its own camera calibration file |
| 2 | OKVIS2 | Keyframe fixed-lag optimisation + pose graph | BRISK keypoints | Yes | None | BSD-3 | 2026-12 | Writes output into the dataset folder; quaternion order differs |
| 3 | Kimera-VIO | GTSAM fixed-lag smoother | Corners + KLT *(unchecked)* | Yes | None | BSD-2 | 2025-02 | Heavy build, 20.04 container; keyframe-rate output *(unchecked)* |
| 4 | OpenVINS | MSCKF + optional SLAM features | KLT or ORB | No | ROS 1 container | GPL-3 | 2025-11 | Needs bags; online calibration on by default |
| 5 | VINS-Fusion | Sliding-window optimisation (Ceres) | KLT | No | ROS 1 | GPL-3 | 2021 (code) | Unmaintained; live playback, timing-dependent |
| 6 | ROVIO | Iterated EKF | Direct patch intensity | No | ROS 1 | BSD | 2024-01 | Dormant, no Dockerfile, mono by default, bag output |

Run every system in Docker with pinned commits and recorded CPU limits. None needs the GPU. Loop closure can be kept off in all six.

**Why OKVIS2 as the sixth:** pure CMake, native EuRoC ASL reader, loop closure is one YAML switch, actively maintained. DM-VIO is mono only; SVO Pro (last commit 2022-08) and MSCKF-VIO are old ROS 1 code; AirSLAM is closer to SLAM; DPVO/DROID-based VIO is a different, GPU/learned comparison class to revisit later.

## Published accuracy (ATE RMSE, metres)

From different papers with different alignments. **Not comparable across rows**; use as rough expectations only.

| System (config) | MH_01 | V1_02 | Source |
|---|---|---|---|
| Basalt stereo VIO | 0.07 | 0.05 | Basalt paper, Table I |
| Basalt stereo VIO | 0.080 | 0.020 | OKVIS2 paper, quoting ORB-SLAM3 paper |
| Basalt stereo VIO | n/a | 0.059 | OpenVINS paper, Table II |
| OKVIS2 stereo VIO, no LC | 0.057 | 0.037 | OKVIS2 paper (yaw+position alignment) |
| OKVIS2 stereo, LC on | 0.044 | 0.021 | OKVIS2 paper |
| Kimera stereo, no LC | 0.11 | 0.08 | Kimera ICRA 2020, Table II (SE3) |
| Kimera stereo + PGO | 0.08 | 0.11 | Kimera ICRA 2020 |
| OpenVINS stereo VIO | not published | 0.056 | OpenVINS paper, Table II |
| OpenVINS mono VIO | not published | 0.096 | OpenVINS paper, Table II |
| VINS-Fusion mono+IMU, no LC | 0.18 | 0.09 | arXiv 1901.03638, Table I |
| VINS-Fusion stereo+IMU, no LC | 0.24 | 0.10 | arXiv 1901.03638, Table I |
| VINS-Fusion with LC | 0.166 | 0.069 | OKVIS2 paper |
| ROVIO mono | 0.21 | 0.10 | Kimera paper, quoting Delmerico & Scaramuzza 2018 (second-hand) |
| ROVIO mono (maplab ROVIOLI) | n/a | 0.131 | OpenVINS paper |

## Per-system notes

### 1. Basalt

- **Repo:** https://gitlab.com/VladyslavUsenko/basalt (the GitHub copy is a mirror). Release 0.1.7.
- **Build:** release binaries for Ubuntu 22.04+ amd64, or source with CMake ≥ 3.24, Ninja and vcpkg. Repo has `.docker/Dockerfile` (22.04).
- **Sensors:** stereo+IMU, plus a VO mode. Loop closure only in the offline `basalt_mapper`.
- **Run:**
  ```
  basalt_vio --dataset-path MH_01_easy --dataset-type euroc \
    --cam-calib <etc>/euroc_ds_calib.json --config-path <etc>/euroc_config.json \
    --show-gui 0 --save-trajectory tum --result-path result.json
  ```
- **Output:** `trajectory.txt` in the working directory, TUM format (`t[s] tx ty tz qx qy qz qw`), IMU pose in world.
- **Speed:** `vio_enforce_realtime: false`, so it runs as fast as possible. Multithreaded; determinism unconfirmed.
- **Caveat:** calibration is Basalt's own double-sphere file, not the dataset's radtan `sensor.yaml`. Record as a fairness caveat.

### 2. OKVIS2

- **Repo:** https://github.com/ethz-mrl/okvis2. A superset, OKVIS2-X, also exists.
- **Dependencies:** glog, gflags, LAPACK, Eigen3, SuiteSparse, Boost, OpenCV; Ceres, BRISK, DBoW2, opengv as submodules. No Dockerfile found.
- **Sensors:** mono/stereo/multi-camera + IMU.
- **Build and run** (option names confirmed, combination untested):
  ```
  git clone --recurse-submodules https://github.com/ethz-mrl/okvis2
  cmake -S okvis2 -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_ROS2=OFF \
        -DUSE_NN=OFF -DHAVE_LIBREALSENSE=OFF && cmake --build build -j
  ./okvis_app_synchronous config/euroc.yaml <copy>/MH_01_easy/mav0/
  ```
- **Config:** set `do_loop_closures: false` and `do_final_ba: false`. `enforce_realtime` is already false.
- **Output:** `okvis2-vio_trajectory.csv`, **written into the dataset folder**, so point it at a copy or symlink tree. Columns: ns timestamp, position, **qx qy qz qw**, velocity, biases; IMU frame.
- **Headless:** calls `cv::imshow` when there are images to show; may need `xvfb-run` *(unchecked)*.

### 3. Kimera-VIO

- **Repo:** https://github.com/MIT-SPARK/Kimera-VIO.
- **Dependencies:** GTSAM 4.2, OpenCV ≥ 3.4 with viz, OpenGV, DBoW2, Kimera-RPGO. Tested on 20.04; open issues about `cv::viz` on 22.04. Use the container.
- **Docker:** `docker build -t kimera_vio -f scripts/docker/Dockerfile .` The Dockerfile clones master of Kimera and Kimera-RPGO, so edit it to pin commits.
- **Sensors:** stereo+IMU, mono+IMU (mono reportedly performs poorly on master, issue #254). Loop closure off by default (`use_lcd`).
- **Data prep:** `scripts/euroc/yamelize.bash -p <dataset>` edits the dataset's yaml files **in place**; run it on a copy.
- **Run:** `./build/stereoVIOEuroc --dataset_type=0 --dataset_path=... --params_folder_path=params/Euroc --flagfile=... --log_output=true --output_path=...` Full flags in `scripts/stereoVIOEuroc.bash`.
- **Determinism:** `parallel_run: 0` for sequential; flag file sets `deterministic_random_number_generator=true`. Turn off `--visualize*`.
- **Output:** `traj_vio.csv`: ns, x y z, qw qx qy qz, velocity, biases. Probably keyframe rate only *(unchecked)*.

### 4. OpenVINS

- **Repo:** https://github.com/rpng/open_vins.
- **Dependencies:** Eigen3, Boost, Ceres, OpenCV 3/4. `-DENABLE_ROS=OFF` builds the library and simulator only, with no EuRoC reader.
- **Docker:** `Dockerfile_ros1_20_04` (ROS 1 Noetic).
- **Sensors:** mono, stereo, N cameras. No loop closure in the core.
- **Run** (serial node, processes the bag sequentially):
  ```
  roslaunch ov_msckf serial.launch config:=euroc_mav max_cameras:=2 use_stereo:=true \
    bag:=/data/V1_02_medium.bag dosave:=true path_est:=/out/traj.txt
  ```
- **MH_01:** launch comments suggest `bag_start:=40` to skip the pickup motion. Apply one policy across all systems.
- **Config:** online extrinsic, intrinsic and time-offset calibration are on by default. For repeatability set `num_opencv_threads=0` and `use_multi_threading_pubs=0`.
- **Output:** text file, timestamps in seconds; frame and quaternion convention *(unchecked)*.
- **Alternative:** a small ASL driver feeding `VioManager` avoids ROS but is our code to maintain.

### 5. VINS-Fusion

- **Repo:** https://github.com/HKUST-Aerial-Robotics/VINS-Fusion. Effectively unmaintained. A ROS 2 fork exists (https://github.com/zinuok/VINS-Fusion-ROS2), fidelity to upstream not evaluated.
- **Dependencies:** ROS Kinetic/Melodic, Ceres, OpenCV, Eigen. Official Dockerfile is ROS Kinetic with Ceres 1.12. Expect patches for OpenCV 4 and Ceres ≥ 2.2 *(unchecked)*.
- **Sensors:** mono+IMU, stereo+IMU, stereo only. Loop closure is a separate `loop_fusion_node`; don't start it.
- **Run:**
  ```
  rosrun vins vins_node config/euroc/euroc_stereo_imu_config.yaml
  rosbag play MH_01_easy.bag
  ```
- **Timing:** stock config has `multiple_thread: 1` and `max_solver_time: 0.04`, so results depend on CPU speed and playback rate. No offline EuRoC runner.
- **Output:** `<output_path>/vio.csv`: ns, position, qw qx qy qz, velocity, trailing comma.

### 6. ROVIO

- **Repo:** https://github.com/ethz-asl/rovio. Dormant; no maintained fork found.
- **Dependencies:** ROS 1 catkin, kindr, `lightweight_filtering` submodule, Eigen, OpenCV. No Dockerfile; we write a Noetic one.
- **Sensors:** mono by default (`ROVIO_NCAM=1`), multi-camera by build flag. No loop closure *(unchecked)*.
- **Build:** `git submodule update --init --recursive; catkin build rovio --cmake-args -DCMAKE_BUILD_TYPE=Release`
- **Run:** `roslaunch rovio rovio_rosbag_node.launch` after editing the hard-coded `rosbag_filename`. Processes the bag offline.
- **Output:** an output bag; needs a converter to TUM. Odometry is world → IMU frame.
- **Config:** online extrinsic calibration (`doVECalibration`) is on by default. An open issue (#262) reports slight run-to-run randomness.

## Rosbags

OpenVINS, VINS-Fusion and ROVIO need **ROS 1 `.bag`** files for `MH_01_easy` and `V1_02_medium`. Two routes:

- **Official bags:** the old `robotics.ethz.ch` links timed out during the survey; the EuRoC page now points to https://doi.org/10.3929/ethz-b-000690084. Check they match the ASL data.
- **Convert our ASL folders:** guarantees identical input across all six. The `rosbags` PyPI package (pure Python, writes ROS 1 bags) is a candidate base.

## Evaluation practice

- **Ground truth:** `mav0/state_groundtruth_estimate0/data.csv` (ns timestamps, quaternion as wxyz, body frame *(unchecked)*). Both sequences have it. Do not use raw `leica0`/`vicon0` directly.
- **Metrics:** ATE RMSE (translation, plus rotation), RPE over segment lengths, completion ratio or time to initialise, runtime.
- **Alignment:** SE3 as headline (what most papers use), 4-DoF yaw+position alongside (the principled choice for VIO, since gravity is observable). Sim3 only for vision-only mono.
- **Tools:** `evo` as the base (needs Python 3.11+; reads EuRoC csv; may lack a 4-DoF mode *(unchecked)*). OpenVINS `ov_eval` supports 4-DoF but runs through ROS. `rpg_trajectory_evaluation` is Python 2 and stale.
- **Harness rules:**
  - Normalise every output to TUM, seconds, IMU frame.
  - Repeat runs (for example 5) and report median and spread.
  - Evaluate at common timestamps as well as every frame, because of keyframe-rate outputs.
  - Keep loop closure off.
  - Log stereo/mono, online-calibration flags and start offset for every run.
- **EuRoC pitfalls:**
  - Ground-truth synchronisation is limited (separate recording systems).
  - MH sequences start with the MAV being picked up, which affects initialisation.
  - The two cameras auto-expose independently.
  - V1_01 ground-truth orientation is wrong (OpenVINS publishes a fix); MH_04 and V2_03 have unequal left/right frame counts. Neither affects our current sequences.

## Open questions

- Basalt V1_02 is published as 0.05, 0.020 and 0.059 in three papers.
- No published OpenVINS MH_01 ATE was found.
- ROVIO accuracy numbers are second-hand.
- The alignment used in the Basalt, OpenVINS and VINS-Fusion tables was not confirmed.
- Untested for all six: native 24.04 builds, headless operation, run-to-run determinism, faster-than-real-time throughput.

## Sources

- **Repos:** [ROVIO](https://github.com/ethz-asl/rovio) · [OpenVINS](https://github.com/rpng/open_vins) · [Kimera-VIO](https://github.com/MIT-SPARK/Kimera-VIO) · [Basalt](https://gitlab.com/VladyslavUsenko/basalt) · [VINS-Fusion](https://github.com/HKUST-Aerial-Robotics/VINS-Fusion) · [OKVIS2](https://github.com/ethz-mrl/okvis2)
- **Papers:** [Basalt](https://arxiv.org/abs/1904.06504) · [OKVIS2](https://arxiv.org/abs/2202.09199) · [Kimera](https://arxiv.org/abs/1910.02490) · [VINS-Fusion](https://arxiv.org/abs/1901.03638) · [OpenVINS](https://pgeneva.com/downloads/papers/Geneva2020ICRA.pdf)
- **Dataset:** [EuRoC MAV](https://projects.asl.ethz.ch/datasets/euroc-mav/)
- **Docs and tools:** [OpenVINS datasets](https://docs.openvins.com/gs-datasets.html) · [OpenVINS evaluation](https://docs.openvins.com/eval-error.html) · [evo](https://github.com/MichaelGrupp/evo) · [rosbags](https://pypi.org/project/rosbags/)
