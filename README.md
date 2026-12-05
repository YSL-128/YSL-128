<img align="right" width="124" src="https://raw.githubusercontent.com/YSL-128/YSL-128/main/assets/portrait.jpg" alt="Shaolong Yang">

# Shaolong Yang · 杨少龙

I’m a master’s student at the University of Hong Kong and a robotics systems software intern at 无界智航 in Shenzhen. I build tools for recording what a robot sees and feels, and for translating a person’s arm movements into robot motion. My work takes me from microcontroller firmware to the software that checks whether sensor recordings line up in time.

[2046359619@qq.com](mailto:2046359619@qq.com)

## Selected projects

### [ExoskeletonSim](https://github.com/YSL-128/ExoskeletonSim)

How can a seven-joint robot arm follow a wearable exoskeleton with a different joint layout? In this offline MuJoCo simulator, movement of the DexCap exoskeleton sets a position target for a Tianji MARVIN M6 arm. The simulator checks the inverse kinematics solution before updating the robot model.

<a href="https://github.com/YSL-128/ExoskeletonSim/blob/main/output/ccs31_real_link/demo.png"><img src="https://raw.githubusercontent.com/YSL-128/ExoskeletonSim/main/output/ccs31_real_link/demo.png" width="480" alt="Blue DexCap exoskeleton beside the orange MARVIN robot arm in the offline simulator"></a>

*The blue exoskeleton supplies the motion. The orange arm shows the simulated result. Alignment with the physical robot’s base has yet to be verified.*

[Run the offline demo](https://github.com/YSL-128/ExoskeletonSim#readme) · [Read the kinematics notes (中文)](https://github.com/YSL-128/ExoskeletonSim/blob/main/README_DEXCAP.md) · [Explore the tests](https://github.com/YSL-128/ExoskeletonSim/tree/main/tests)

### [Robotics lab notes](https://github.com/YSL-128/robotics-lab-notes)

Three lab projects follow the same task from a simulated sorting cell to a camera-guided ABB arm and then to a mobile manipulator. The notes include two small Python tools you can run without a robot. One inspects a RobotStudio station package, and the other shows how the mobile base’s heading changes the meaning of a measured displacement.

<a href="https://github.com/YSL-128/robotics-lab-notes#vision-guided-sorting-on-an-abb-arm"><img src="https://raw.githubusercontent.com/YSL-128/robotics-lab-notes/main/images/sorted-blocks.png" width="480" alt="Two blue blocks in the receiving bin of the ABB sorting station"></a>

*Two blue blocks in the receiving bin after a vision-guided sorting run.*

### Embedded systems

- [ESP32 BLE yaw control](https://github.com/YSL-128/ESP32_BLE_Yaw_Control) connects an Xbox gamepad to two ESP32-C3 boards. The Windows client displays the requested and measured headings so I can inspect how the steering responds.
- [Xbox controller input over BLE](https://github.com/YSL-128/Xbox_control_switch) is the earlier PC-only prototype. It turns thumbstick movements into discrete commands for a Bluetooth peripheral.
- [ESP32-C3 telemetry logger](https://github.com/YSL-128/esp32c3-telemetry-logger) records orientation samples from a serial connection to an SD card. The standalone sketch can be tested with synthetic input.

## Industry projects

These are projects I’ve contributed to at work. Their repositories are private.

| Project | My work |
| --- | --- |
| Ego-Pro multimodal capture | Recording first-person video, tactile glove readings and pose data in a shared session for replay and analysis. |
| Orbbec capture tools | Checking stereo recordings for left–right timing differences and dropped frames. |
| Tactile glove console | Visualizing signals across the hand and following individual sensor readings over time. |
| GELLO firmware and desktop tools | Maintaining microcontroller firmware and the desktop tools used to update and check it. |
| Tianji dual-arm teleoperation | Working on reference-pose recovery and tools that preview how encoder input maps to arm movement. |

## Education

- **The University of Hong Kong** · [MSc(Eng) in Robotics and Intelligent Systems](https://mscadmissions.engg.hku.hk/master-of-science-in-engineering-in-robotics-intelligent-systems/), September 2025 – present.
- **Zhengzhou University** · Bachelor’s degree in Electronic Information Engineering, September 2021 – June 2025.

## Experience

| Period | Organization | Focus |
| --- | --- | --- |
| July 2026 – present | 无界智航, Shenzhen | Robotics systems software intern working on multimodal data collection and teleoperation. |
| April – July 2026 | Robotics laboratory, Tsinghua University | Internship on dual-arm control for a mobile manipulator. |
| September 2025 – June 2026 | Airlab, The University of Hong Kong | Embedded systems development for synchronized sensor logging and heading estimation. |
| November 2024 – February 2025 | Institute of Computing Technology, Chinese Academy of Sciences | Camera capture and inference benchmarking on edge devices. |
