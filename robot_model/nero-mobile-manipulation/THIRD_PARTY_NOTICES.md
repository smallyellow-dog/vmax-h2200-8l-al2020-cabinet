# 第三方来源

- **AgileX Robotics [agx_arm_sim](https://github.com/agilexrobotics/agx_arm_sim)**。NERO 原始网格来自 `mujoco/agilex_arm/agilex_nero/assets`，上游 README 声明 MIT。仓库内未修改的 NERO 网格经过本地来源哈希比对。`models/nero/assets/collision_components/` 为原项目基于 NERO 网格生成的凸分解。MIT 条款见 [models/nero/LICENSE-MIT.txt](models/nero/LICENSE-MIT.txt)。
- **AgileX Robotics [mobile_aloha_sim 的 split_aloha 分支](https://github.com/agilexrobotics/mobile_aloha_sim/tree/split_aloha)**。底盘和升降机构的模型关系参考其 `split_aloha_mid_360` 包，本地原始包清单标记为 BSD。此仓库用简单几何显示底盘结构，未附原分支的 DAE、STL 或转换出的结构视觉网格。
- **[MuJoCo](https://github.com/google-deepmind/mujoco)、[Nav2](https://github.com/ros-navigation/navigation2) 和 [SLAM Toolbox](https://github.com/SteveMacenski/slam_toolbox)**。通过软件包安装和调用，各软件包遵循各自的许可条款。
- **[Extended-UDE 作者项目](https://github.com/SwonGao/Mobile-Manipulator-Simulator)**。用于算法思路和对照参考。仓库内 `ude_feedback.py` 是本项目的关节残差实现。

本项目自有代码的发布许可由维护者决定。此清单记录第三方来源和所附网格条款。
