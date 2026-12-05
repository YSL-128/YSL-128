# YSL-128

I work on robot arm kinematics and motion retargeting. I’m interested in how a robot can follow a person’s arm movement when the robot and the wearable exoskeleton have different joint layouts.

## [ExoskeletonSim](https://github.com/YSL-128/ExoskeletonSim)

I use this offline MuJoCo simulator to explore that question with a DexCap exoskeleton and a seven-joint Tianji MARVIN M6 robot arm. The simulator tracks how far the DexCap’s seventh joint moves from a reference pose. It turns that displacement into a target for MARVIN, holds the target orientation fixed, and checks the inverse kinematics solution in MuJoCo before updating the robot model.

<a href="https://github.com/YSL-128/ExoskeletonSim/blob/main/output/ccs31_real_link/demo.png"><img src="https://raw.githubusercontent.com/YSL-128/ExoskeletonSim/main/output/ccs31_real_link/demo.png" width="600" alt="Offline simulation with the blue DexCap exoskeleton on the left and the orange MARVIN robot arm on the right."></a>

*Blue is the source exoskeleton and orange is the simulated robot. This example runs without hardware. Alignment with the physical robot’s base has yet to be verified.*

[Run the offline demo](https://github.com/YSL-128/ExoskeletonSim#readme) · [Read the kinematics notes (中文)](https://github.com/YSL-128/ExoskeletonSim/blob/main/README_DEXCAP.md) · [Explore the tests](https://github.com/YSL-128/ExoskeletonSim/tree/main/tests)
