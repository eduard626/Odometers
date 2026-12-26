# VIO systems survey for the EuRoC benchmark

Survey date: 2026-12-26. The source of this survey is web research only. **We did not build or run a system.** The commands come from repositories and documents, and we did not test them. The mark *(unchecked)* shows a fact that we did not confirm in a primary source.

## Setup

- **Machine:** Ubuntu 24.04, GCC 13.3, CMake 3.28, 20 cores, 31 GB RAM, RTX 3080 10 GB. No ROS. Docker 27. The default Python is 3.10.
- **Data:** `MH_01_easy` and `V1_02_medium` in the ASL folder format (`mav0/cam0`, `cam1`, `imu0`, `state_groundtruth_estimate0`). We do not have rosbags.
- **Scope:** six VIO systems. Full SLAM systems (for example ORB-SLAM3) come later.

## Recommended integration order

| Order | System | Estimator | Front end | Reads ASL | ROS | Licence | Last commit | Primary difficulty |
|---|---|---|---|---|---|---|---|---|
| 1 | Basalt | Sliding-window BA, square-root marginalisation | Patch optical flow | Yes | None | BSD-3 | 2026-03 | Its own camera calibration file |
| 2 | OKVIS2 | Keyframe fixed-lag optimisation + pose graph | BRISK keypoints | Yes | None | BSD-3 | 2026-12 | Output goes into the dataset folder. Different quaternion order |
| 3 | Kimera-VIO | GTSAM fixed-lag smoother | Corners + KLT *(unchecked)* | Yes | None | BSD-2 | 2025-02 | Large build, 20.04 container. Output at keyframe rate *(unchecked)* |
| 4 | OpenVINS | MSCKF + optional SLAM features | KLT or ORB | No | ROS 1 container | GPL-3 | 2025-11 | Bags are necessary. Online calibration is on by default |
| 5 | VINS-Fusion | Sliding-window optimisation (Ceres) | KLT | No | ROS 1 | GPL-3 | 2021 (code) | No maintenance. Live playback, thus results change with timing |
| 6 | ROVIO | Iterated EKF | Direct patch intensity | No | ROS 1 | BSD | 2024-01 | Not active, no Dockerfile, monocular by default, bag output |

Run each system in Docker. Pin the commits and record the CPU limits. No system uses the GPU. You can keep loop closure off in all six systems.

**Reasons for OKVIS2 as system 6:**

- It builds with CMake only.
- It reads the EuRoC ASL format.
- One YAML switch sets loop closure to off.
- The maintenance is active.

We did not select these systems:

- DM-VIO: monocular only.
- SVO Pro (last commit 2022-08) and MSCKF-VIO: old ROS 1 code.
- AirSLAM: nearer to a SLAM system.
- VIO based on DPVO or DROID: a different comparison class (GPU, learned). Examine it again later.

## Published accuracy (ATE RMSE, metres)

The values come from different papers with different alignments. **Do not compare the rows.** Use the values only as approximate expectations.

| System (configuration) | MH_01 | V1_02 | Source |
|---|---|---|---|
| Basalt stereo VIO | 0.07 | 0.05 | Basalt paper, Table I |
| Basalt stereo VIO | 0.080 | 0.020 | OKVIS2 paper, from the ORB-SLAM3 paper |
| Basalt stereo VIO | n/a | 0.059 | OpenVINS paper, Table II |
| OKVIS2 stereo VIO, no LC | 0.057 | 0.037 | OKVIS2 paper (yaw + position alignment) |
| OKVIS2 stereo, LC on | 0.044 | 0.021 | OKVIS2 paper |
| Kimera stereo, no LC | 0.11 | 0.08 | Kimera ICRA 2020, Table II (SE3) |
| Kimera stereo + PGO | 0.08 | 0.11 | Kimera ICRA 2020 |
| OpenVINS stereo VIO | not published | 0.056 | OpenVINS paper, Table II |
| OpenVINS mono VIO | not published | 0.096 | OpenVINS paper, Table II |
| VINS-Fusion mono + IMU, no LC | 0.18 | 0.09 | arXiv 1901.03638, Table I |
| VINS-Fusion stereo + IMU, no LC | 0.24 | 0.10 | arXiv 1901.03638, Table I |
| VINS-Fusion with LC | 0.166 | 0.069 | OKVIS2 paper |
| ROVIO mono | 0.21 | 0.10 | Kimera paper, from Delmerico & Scaramuzza 2018 (second-hand) |
| ROVIO mono (maplab ROVIOLI) | n/a | 0.131 | OpenVINS paper |

LC = loop closure. PGO = pose graph optimisation.

## System notes

### 1. Basalt

- **Repository:** https://gitlab.com/VladyslavUsenko/basalt. The GitHub repository is a mirror. Release 0.1.7.
- **Build:** release binaries for Ubuntu 22.04 and later (amd64), or source with CMake ≥ 3.24, Ninja and vcpkg. The repository has `.docker/Dockerfile` (22.04).
- **Sensors:** stereo + IMU, and a VO mode. Loop closure is only in the offline `basalt_mapper`.
- **Run:**
  ```
  basalt_vio --dataset-path MH_01_easy --dataset-type euroc \
    --cam-calib <etc>/euroc_ds_calib.json --config-path <etc>/euroc_config.json \
    --show-gui 0 --save-trajectory tum --result-path result.json
  ```
- **Output:** `trajectory.txt` in the work directory. TUM format (`t[s] tx ty tz qx qy qz qw`), IMU pose in the world frame.
- **Speed:** `vio_enforce_realtime` is `false`, thus Basalt runs at maximum speed. Basalt uses many threads. We did not confirm that the results are the same in each run.
- **Calibration:** Basalt uses its own double-sphere calibration file, not the radtan `sensor.yaml` of the dataset. Record this difference in the results.

### 2. OKVIS2

- **Repository:** https://github.com/ethz-mrl/okvis2. A larger version, OKVIS2-X, also exists.
- **Dependencies:** glog, gflags, LAPACK, Eigen3, SuiteSparse, Boost, OpenCV. Ceres, BRISK, DBoW2 and opengv are submodules. We did not find a Dockerfile.
- **Sensors:** one camera, stereo or more cameras, with IMU.
- **Build and run** (we confirmed the option names, but we did not test this set of options):
  ```
  git clone --recurse-submodules https://github.com/ethz-mrl/okvis2
  cmake -S okvis2 -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_ROS2=OFF \
        -DUSE_NN=OFF -DHAVE_LIBREALSENSE=OFF && cmake --build build -j
  ./okvis_app_synchronous config/euroc.yaml <copy>/MH_01_easy/mav0/
  ```
- **Configuration:** set `do_loop_closures: false` and `do_final_ba: false`. `enforce_realtime` is `false` by default.
- **Output:** `okvis2-vio_trajectory.csv`. OKVIS2 writes this file **into the dataset folder**. Thus give OKVIS2 a copy or a symlink tree of the data.
- **Output columns:** timestamp in nanoseconds, position, **qx qy qz qw**, velocity, biases. The frame is the IMU frame.
- **Display:** OKVIS2 calls `cv::imshow` when it has images to show. `xvfb-run` is possibly necessary *(unchecked)*.

### 3. Kimera-VIO

- **Repository:** https://github.com/MIT-SPARK/Kimera-VIO.
- **Dependencies:** GTSAM 4.2, OpenCV ≥ 3.4 with viz, OpenGV, DBoW2, Kimera-RPGO. The authors tested on 20.04. Open issues report problems with `cv::viz` on 22.04. Use the container.
- **Docker:** `docker build -t kimera_vio -f scripts/docker/Dockerfile .` The Dockerfile clones the `master` branch of Kimera-VIO and Kimera-RPGO. Change the Dockerfile to pin the commits.
- **Sensors:** stereo + IMU, mono + IMU. Issue #254 reports low accuracy for mono on `master`. Loop closure is off by default (`use_lcd`).
- **Data preparation:** `scripts/euroc/yamelize.bash -p <dataset>` changes the YAML files of the dataset **in place**. Run the script on a copy of the data.
- **Run:** `./build/stereoVIOEuroc --dataset_type=0 --dataset_path=... --params_folder_path=params/Euroc --flagfile=... --log_output=true --output_path=...` The full list of flags is in `scripts/stereoVIOEuroc.bash`.
- **Repeatable runs:** set `parallel_run: 0` for sequential operation. The flag file sets `deterministic_random_number_generator=true`. Set the `--visualize*` flags to off.
- **Output:** `traj_vio.csv`: nanoseconds, x y z, qw qx qy qz, velocity, biases. The output rate is possibly the keyframe rate *(unchecked)*.

### 4. OpenVINS

- **Repository:** https://github.com/rpng/open_vins.
- **Dependencies:** Eigen3, Boost, Ceres, OpenCV 3 or 4. With `-DENABLE_ROS=OFF` you get only the library and the simulator. That build cannot read EuRoC data.
- **Docker:** `Dockerfile_ros1_20_04` (ROS 1 Noetic).
- **Sensors:** one camera, stereo or N cameras. The core has no loop closure.
- **Run** (the serial node reads the bag in sequence):
  ```
  roslaunch ov_msckf serial.launch config:=euroc_mav max_cameras:=2 use_stereo:=true \
    bag:=/data/V1_02_medium.bag dosave:=true path_est:=/out/traj.txt
  ```
- **MH_01:** the launch file recommends `bag_start:=40`. This option removes the start, where a person lifts the MAV. Use one start policy for all systems.
- **Configuration:** online calibration of extrinsics, intrinsics and time offset is on by default. For repeatable runs, set `num_opencv_threads=0` and `use_multi_threading_pubs=0`.
- **Output:** a text file with timestamps in seconds. We did not confirm the frame and the quaternion order *(unchecked)*.
- **Alternative:** write a small ASL driver for `VioManager`. Then ROS is not necessary, but we must maintain the driver.

### 5. VINS-Fusion

- **Repository:** https://github.com/HKUST-Aerial-Robotics/VINS-Fusion. The repository has no maintenance. A ROS 2 fork exists (https://github.com/zinuok/VINS-Fusion-ROS2). We did not compare the fork with the original.
- **Dependencies:** ROS Kinetic or Melodic, Ceres, OpenCV, Eigen. The official Dockerfile uses ROS Kinetic with Ceres 1.12. Patches are possibly necessary for OpenCV 4 and Ceres ≥ 2.2 *(unchecked)*.
- **Sensors:** mono + IMU, stereo + IMU, stereo only. Loop closure is a different node (`loop_fusion_node`). Do not start that node.
- **Run:**
  ```
  rosrun vins vins_node config/euroc/euroc_stereo_imu_config.yaml
  rosbag play MH_01_easy.bag
  ```
- **Timing:** the default configuration has `multiple_thread: 1` and `max_solver_time: 0.04`. Thus the results change with CPU speed and playback rate. VINS-Fusion has no offline program for EuRoC.
- **Output:** `<output_path>/vio.csv`: nanoseconds, position, qw qx qy qz, velocity. Each line has a comma at the end.

### 6. ROVIO

- **Repository:** https://github.com/ethz-asl/rovio. The repository is not active. We did not find a fork with maintenance.
- **Dependencies:** ROS 1 catkin, kindr, the `lightweight_filtering` submodule, Eigen, OpenCV. The repository has no Dockerfile. We must write a Noetic Dockerfile.
- **Sensors:** monocular by default (`ROVIO_NCAM=1`). A build flag gives more cameras. No loop closure *(unchecked)*.
- **Build:** `git submodule update --init --recursive; catkin build rovio --cmake-args -DCMAKE_BUILD_TYPE=Release`
- **Run:** set `rosbag_filename` in the launch file. Then run `roslaunch rovio rovio_rosbag_node.launch`. ROVIO reads the bag offline.
- **Output:** an output bag. A converter to TUM is necessary. The odometry is from the world frame to the IMU frame.
- **Configuration:** online extrinsic calibration (`doVECalibration`) is on by default. Open issue #262 reports small differences between runs.

## Rosbags

OpenVINS, VINS-Fusion and ROVIO read **ROS 1 `.bag`** files only. Bags of `MH_01_easy` and `V1_02_medium` are necessary. There are two options:

- **Official bags:** the old `robotics.ethz.ch` links did not respond during the survey. The EuRoC page now points to https://doi.org/10.3929/ethz-b-000690084. Make sure that the bags agree with the ASL data.
- **Conversion of the ASL folders:** all six systems then get the same input. The `rosbags` PyPI package can write ROS 1 bags without ROS.

## Evaluation practice

- **Ground truth:** use `mav0/state_groundtruth_estimate0/data.csv`. It has timestamps in nanoseconds and the quaternion as wxyz, in the body frame *(unchecked)*. The two sequences have this file. Do not use the raw `leica0` or `vicon0` data directly.
- **Metrics:** ATE RMSE (translation and rotation), RPE for different segment lengths, completion ratio or time to initialise, and run time.
- **Alignment:**
  - Report SE3 as the primary value. Most papers use SE3.
  - Also report the 4-DoF alignment (yaw + position). It is the correct alignment for VIO, because the IMU measures gravity.
  - Use Sim3 only for vision-only mono.
- **Tools:**
  - Use `evo` as the base. It reads the EuRoC csv format. Python 3.11 or later is necessary. It possibly has no 4-DoF mode *(unchecked)*.
  - OpenVINS `ov_eval` has a 4-DoF mode, but it runs through ROS.
  - Do not use `rpg_trajectory_evaluation`. It uses Python 2 and has no maintenance.
- **Harness rules:**
  - Convert each output to TUM format, seconds, IMU frame.
  - Do each run again (for example 5 times). Report the median and the spread.
  - Evaluate at common timestamps and at each frame, because some systems give output at the keyframe rate.
  - Keep loop closure off.
  - For each run, record stereo or mono, the online calibration flags and the start offset.
- **EuRoC problems:**
  - Ground truth and sensors come from different recorders. Thus the time alignment has limits.
  - In the MH sequences, a person lifts the MAV at the start. This has an effect on initialisation.
  - The two cameras set their exposure independently.
  - The ground-truth orientation of V1_01 is wrong. OpenVINS publishes a corrected file.
  - MH_04 and V2_03 have different frame counts for the left and right cameras.
  - The last two problems do not affect our two sequences.

## Open questions

- Three papers give three values for Basalt on V1_02: 0.05, 0.020 and 0.059.
- We did not find a published ATE for OpenVINS on MH_01.
- The accuracy values for ROVIO are second-hand.
- We did not confirm the alignment in the Basalt, OpenVINS and VINS-Fusion tables.
- For all six systems, we did not test these items:
  - a build on 24.04 without a container
  - operation without a display
  - the same results in each run
  - speed faster than real time

## Sources

- **Repositories:** [ROVIO](https://github.com/ethz-asl/rovio) · [OpenVINS](https://github.com/rpng/open_vins) · [Kimera-VIO](https://github.com/MIT-SPARK/Kimera-VIO) · [Basalt](https://gitlab.com/VladyslavUsenko/basalt) · [VINS-Fusion](https://github.com/HKUST-Aerial-Robotics/VINS-Fusion) · [OKVIS2](https://github.com/ethz-mrl/okvis2)
- **Papers:** [Basalt](https://arxiv.org/abs/1904.06504) · [OKVIS2](https://arxiv.org/abs/2202.09199) · [Kimera](https://arxiv.org/abs/1910.02490) · [VINS-Fusion](https://arxiv.org/abs/1901.03638) · [OpenVINS](https://pgeneva.com/downloads/papers/Geneva2020ICRA.pdf)
- **Dataset:** [EuRoC MAV](https://projects.asl.ethz.ch/datasets/euroc-mav/)
- **Documents and tools:** [OpenVINS datasets](https://docs.openvins.com/gs-datasets.html) · [OpenVINS evaluation](https://docs.openvins.com/eval-error.html) · [evo](https://github.com/MichaelGrupp/evo) · [rosbags](https://pypi.org/project/rosbags/)
