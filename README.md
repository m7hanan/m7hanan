<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2600&pause=1000&color=3FB950&center=true&vCenter=true&width=760&height=48&lines=hanan%40robotics%3A~%24+whoami;Robotics+R%26D+%7C+Autonomous+Systems+%7C+Edge+AI;Rust+Zero-Copy+IPC+%C2%B7+ROS+2+Jazzy+%C2%B7+Jetson+TensorRT;Building+Real-Time+Robotic+Systems+from+Silicon+to+Autonomy)](https://github.com/m7hanan)

<p>
  <a href="https://m7hanan.github.io">
    <img src="https://img.shields.io/badge/PORTFOLIO-161B22?style=for-the-badge&logo=vercel&logoColor=3FB950" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/mohamed-hanan-ibrahim-a3885b341">
    <img src="https://img.shields.io/badge/in-LINKEDIN-161B22?style=for-the-badge&labelColor=0A66C2" alt="LinkedIn" />
  </a>
  <a href="mailto:m7hanan@gmail.com">
    <img src="https://img.shields.io/badge/EMAIL-161B22?style=for-the-badge&logo=gmail&logoColor=F78166" alt="Email" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=m7hanan&label=VIEWS&color=3FB950&style=for-the-badge" alt="Profile Views" />
</p>

</div>

---

### `> cat /etc/hanan.toml`

```toml
[identity]
name         = "Hanan Ibrahim"
handle       = "m7hanan"
role         = "Robotics R&D | Autonomous Systems | Embedded Systems | Edge AI"
education    = "B.Eng.Tech (Hons) in Instrumentation & Automation @ University of Colombo"
location     = "Sri Lanka"
status       = "Final-year undergrad (Graduating Jul 2027) · Open to Robotics R&D roles"

[current_research]
title        = "Rust Zero-Copy IPC Middleware for Robotics Sensor Data"
architecture = "POSIX Shared Memory + Concurrent Atomic Seqlock Ring Buffer"
baseline     = "ROS 2 Jazzy / Fast DDS"
verified     = "1.56M concurrent scans (0 torn reads) · 1.44M Python mmap decodes · 44/44 tests"

[experience]
2026_intern  = "Research Assistant @ Centre for Defense Research & Development (AI & real-time DAQ)"
2025_teach   = "Robotics Instructor @ ESDA Robotics Camp (Arduino / ESP32 hardware & debugging)"

[core_focus]
autonomy     = ["ROS 2 Jazzy/Humble", "Nav2", "SLAM Toolbox", "AMCL", "BehaviorTree.CPP"]
systems      = ["Rust", "C++17", "C", "Python", "Linux", "POSIX IPC", "Fast DDS"]
hardware     = ["NVIDIA Jetson Orin", "Raspberry Pi 4", "ESP32", "LiDAR", "IMU", "OpenCR/DYNAMIXEL"]
perception   = ["TensorRT FP16", "YOLOv5/v8", "OpenCV", "PyTorch", "GStreamer"]
```

---

### `> ls -la ~/featured-systems/`

| System / Repo | Domain | Highlights & Verified Metrics |
| :--- | :--- | :--- |
| [**`ros2_ipc_benchmark`**](https://github.com/m7hanan/ros2_ipc_benchmark) | `Rust` · `ROS 2` · `IPC` | Zero-copy POSIX shared-memory IPC & atomic seqlock ring buffer vs. ROS 2 Jazzy/Fast DDS (`1.56M` scans, `0` torn reads, `44` automated tests) |
| [**`TurtleBot3-Autonomous-Inspection-ROS2`**](https://github.com/m7hanan/TurtleBot3-Autonomous-Inspection-ROS2) | `ROS 2 Jazzy` · `Nav2` · `SLAM` | Waffle Pi + RPi 4 autonomous navigation with LDS-02 LiDAR scan normalization (`224`-beam grid), live SLAM (`~10 Hz`, `0.05 m` grid) & AMCL |
| [**`EdgeForge-Vision`**](https://github.com/m7hanan/EdgeForge-Vision) | `Jetson Orin` · `TensorRT` | Industrial conveyor AI inspection running at **`40–50 FPS` (FP16)** with multithreaded GStreamer, GPIO relay sorting, Flask UI & PDF reports |
| [**`robot_bt_task`**](https://github.com/m7hanan/robot_bt_task) | `C++17` · `BehaviorTree.CPP` | Modular C++17 robot task planner using `BehaviorTree.CPP v4` with custom action/condition nodes and sequence/fallback recovery logic |
| [**`rpi4-ubuntu24-imx219-libcamera-fix`**](https://github.com/m7hanan/rpi4-ubuntu24-imx219-libcamera-fix) | `Linux` · `ARM64` · `C++` | Upstream VC4 metadata-buffer patch for `libcamera 0.2.0` fixing IMX219 CSI camera capture & streaming on Raspberry Pi 4 (Ubuntu 24.04) |
| [**`YOLOv5-AirSim-Autonomy`**](https://github.com/m7hanan/YOLOv5-AirSim-Autonomy) | `AirSim` · `YOLOv5` · `UAV` | End-to-end simulated drone perception-to-action pipeline with obstacle avoidance, waypoint navigation & autonomous takeoff/landing |

---

### `> cat ~/.config/toolchain`

<table>
  <tr>
    <td width="190"><b>Robotics & Autonomy</b></td>
    <td>
      <img src="https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2" />
      <img src="https://img.shields.io/badge/Nav2-0D1117?style=flat-square&logo=ros&logoColor=3FB950" alt="Nav2" />
      <img src="https://img.shields.io/badge/SLAM_Toolbox-0D1117?style=flat-square&logo=openstreetmap&logoColor=58A6FF" alt="SLAM Toolbox" />
      <img src="https://img.shields.io/badge/BehaviorTree.CPP-0D1117?style=flat-square&logo=cplusplus&logoColor=58A6FF" alt="BehaviorTree.CPP" />
      <img src="https://img.shields.io/badge/Fast_DDS-0D1117?style=flat-square&logo=databricks&logoColor=F78166" alt="Fast DDS" />
      <img src="https://img.shields.io/badge/AirSim-0D1117?style=flat-square&logo=unrealengine&logoColor=white" alt="AirSim" />
    </td>
  </tr>
  <tr>
    <td><b>Systems & Languages</b></td>
    <td>
      <img src="https://img.shields.io/badge/Rust-0D1117?style=flat-square&logo=rust&logoColor=F78166" alt="Rust" />
      <img src="https://img.shields.io/badge/C++17-0D1117?style=flat-square&logo=cplusplus&logoColor=58A6FF" alt="C++17" />
      <img src="https://img.shields.io/badge/C-0D1117?style=flat-square&logo=c&logoColor=A8B9CC" alt="C" />
      <img src="https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=3FB950" alt="Python" />
      <img src="https://img.shields.io/badge/Linux-0D1117?style=flat-square&logo=linux&logoColor=FCC624" alt="Linux" />
      <img src="https://img.shields.io/badge/POSIX_IPC-0D1117?style=flat-square&logo=gnubash&logoColor=3FB950" alt="POSIX IPC" />
      <img src="https://img.shields.io/badge/Git-0D1117?style=flat-square&logo=git&logoColor=F05032" alt="Git" />
    </td>
  </tr>
  <tr>
    <td><b>Embedded & Hardware</b></td>
    <td>
      <img src="https://img.shields.io/badge/NVIDIA_Jetson-0D1117?style=flat-square&logo=nvidia&logoColor=76B900" alt="NVIDIA Jetson" />
      <img src="https://img.shields.io/badge/Raspberry_Pi-0D1117?style=flat-square&logo=raspberrypi&logoColor=C51A4A" alt="Raspberry Pi" />
      <img src="https://img.shields.io/badge/ESP32-0D1117?style=flat-square&logo=espressif&logoColor=E7352C" alt="ESP32" />
      <img src="https://img.shields.io/badge/Arduino_/_AVR-0D1117?style=flat-square&logo=arduino&logoColor=00979D" alt="Arduino" />
      <img src="https://img.shields.io/badge/LiDAR_%7C_IMU_%7C_DYNAMIXEL-0D1117?style=flat-square&logo=microchip&logoColor=58A6FF" alt="Sensors" />
    </td>
  </tr>
  <tr>
    <td><b>AI & Perception</b></td>
    <td>
      <img src="https://img.shields.io/badge/PyTorch-0D1117?style=flat-square&logo=pytorch&logoColor=EE4C2C" alt="PyTorch" />
      <img src="https://img.shields.io/badge/OpenCV-0D1117?style=flat-square&logo=opencv&logoColor=5C3EE8" alt="OpenCV" />
      <img src="https://img.shields.io/badge/TensorRT-0D1117?style=flat-square&logo=nvidia&logoColor=76B900" alt="TensorRT" />
      <img src="https://img.shields.io/badge/YOLOv5%2Fv8-0D1117?style=flat-square&logo=ultralytics&logoColor=58A6FF" alt="YOLO" />
      <img src="https://img.shields.io/badge/GStreamer-0D1117?style=flat-square&logo=gstreamer&logoColor=3FB950" alt="GStreamer" />
    </td>
  </tr>
</table>

---

### `> ./telemetry --live`

<div align="center">

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=m7hanan&show_icons=true&hide_border=true&bg_color=0D1117&title_color=3FB950&icon_color=58A6FF&text_color=C9D1D9&ring_color=3FB950" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=m7hanan&layout=compact&hide_border=true&bg_color=0D1117&title_color=3FB950&text_color=C9D1D9" alt="Top Languages" />
</p>

<p>
  <img src="https://streak-stats.demolab.com?user=m7hanan&theme=github-dark-blue&hide_border=true&background=0D1117&ring=3FB950&fire=58A6FF&currStreakLabel=3FB950&sideLabels=C9D1D9&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=8B949E" alt="GitHub Streak" />
</p>

<p>
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=m7hanan&bg_color=0D1117&color=C9D1D9&line=3FB950&point=58A6FF&area=true&area_color=3FB950&hide_border=true&custom_title=Contribution%20Telemetry" alt="Contribution Activity Graph" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/m7hanan/m7hanan/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/m7hanan/m7hanan/output/github-contribution-grid-snake.svg" />
  <img alt="GitHub Contribution Grid Snake" src="https://raw.githubusercontent.com/m7hanan/m7hanan/output/github-contribution-grid-snake-dark.svg" />
</picture>

</div>

---

<div align="center">
  <sub><code>$ exit 0 // Open to Robotics R&D, Autonomous Systems & Edge AI collaborations</code></sub>
</div>
