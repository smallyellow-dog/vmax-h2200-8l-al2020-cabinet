# VMAX H2200 八层料盘识别柜 · 20×20 铝型材版

本仓库交接 SOLIDWORKS 2025 柜体模型、采购装配资料，以及双 NERO 机械臂水平取盘的高度分析与 MuJoCo 仿真结果。

**[下载整套模型包（ZIP，25.4 MiB）](VMAX_H2200_8L_AL2020_SW2025.zip?raw=true)** · [交接文档](VMAX_H2200_8L_AL2020/VMAX料盘识别柜与机械臂水平抓取交接文档.md) · [使用说明](VMAX_H2200_8L_AL2020/使用说明.md) · [采购 BOM](VMAX_H2200_8L_AL2020/工程资料/铝型材与连接件清单.csv) · [MuJoCo 验证报告](sim_reports/sim_verify/mujoco_height_verify_report.md)

原始 ZIP 含 86 个原生 CAD 文件、工程资料、使用说明及生成器。请完整解压，保留 `CAD` 内的装配引用关系。交接文档和仿真资料可从本页单独打开。

## 总装与机架

| 总装（SLDASM） | 独立机架（SLDASM） | 列 × 层 | 格数 | 落座宽 × 深 × 高（mm） |
|---|---|---:|---:|---:|
| [A01 双列取盘演示](VMAX_H2200_8L_AL2020/CAD/A01_双列十六格_取盘演示.SLDASM) | [F01 双列机架](VMAX_H2200_8L_AL2020/CAD/F01_机架_2020_2列.SLDASM) | 2 × 8 | 16 | 688 × 349.5 × 2200 |
| [A02 七列检测柜](VMAX_H2200_8L_AL2020/CAD/A02_检测柜_七列八层.SLDASM) | [F02 七列机架](VMAX_H2200_8L_AL2020/CAD/F02_机架_2020_7列.SLDASM) | 7 × 8 | 56 | 2373 × 349.5 × 2200 |
| [A03 十六列产线柜](VMAX_H2200_8L_AL2020/CAD/A03_产线柜_十六列八层.SLDASM) | [F03 十六列机架](VMAX_H2200_8L_AL2020/CAD/F03_机架_2020_16列.SLDASM) | 16 × 8 | 128 | 5406 × 349.5 × 2200 |

计入前侧螺钉头后，安装静深至少 **351 mm**。A01 抽出料盘时总深为 546 mm，柜前还需预留机械臂作业空间。

[模型清单](VMAX_H2200_8L_AL2020/工程资料/模型清单.csv) · [机架安装坐标](VMAX_H2200_8L_AL2020/工程资料/机架安装坐标.csv) · [M5 紧固位与槽螺母预装表](VMAX_H2200_8L_AL2020/工程资料/M5紧固位与槽螺母预装表.csv)

## 八层标高与水平取盘

单格净宽 × 深 × 高为 **325 × 212 × 68 mm**，列距 337 mm。**68 mm 净高 + 12 mm 板厚 = 80 mm 层距**。下表以地面为零点，按层板承载上表面从下往上读数。[查看八层尺寸表](VMAX_H2200_8L_AL2020/工程资料/八层尺寸表.csv)

| 层号 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 承载面标高（mm） | 1360 | 1440 | 1520 | 1600 | 1680 | 1760 | 1840 | 1920 |
| 格顶标高（mm） | 1428 | 1508 | 1588 | 1668 | 1748 | 1828 | 1908 | 1988 |

MuJoCo 原生 600 mm、780 A、780 B 三种升降方案的**共用黄金区间为 1360–2028 mm**。新版八层承载面 **1360–1920 mm** 全部落在区间内，首层恰在下界，顶层距上界还有 108 mm。

> **联调前需复核取盘间隙。** 原仿真采用 108 mm 净高、120 mm 层距、20 mm 上托。新版 A01 的 50 mm 占位盘抬升 16 mm 后仅余 2 mm，不能沿用 20 mm 上托量。实盘与夹爪定型后需按新版尺寸复跑碰撞验证。

[工作空间分析](sim_reports/workspace_height_report.md) · [仿真扫描数据（JSON）](sim_reports/sim_verify/sim_sweep_results.json) · [夹爪与料盘设计](sim_reports/gripper_tray_design.md) · [设计图](sim_reports/design_blueprint.svg) · [指爪对（STL）](sim_reports/gripper_finger_pair_v1.stl) · [手柄（STL）](sim_reports/tray_handle_v1.stl)

**机器人本体模型源文件**：[nero.urdf](robot_model/nero.urdf) · [tools.json](robot_model/tools.json) · [scene_mobile.xml（MuJoCo 整机）](robot_model/nero-mobile-manipulation/scene_mobile.xml) · [models 网格目录（32 个文件）](robot_model/nero-mobile-manipulation/models)

## 图示

| A02 七列检测柜 | A01 铝型材机架与角码节点 |
|---|---|
| ![A02 检测柜总览](VMAX_H2200_8L_AL2020/工程资料/A02_总览.png) | ![A01 机架和角码节点特写](VMAX_H2200_8L_AL2020/工程资料/A01_2020%20铝型材机架与角码节点特写_参数预览.png) |

下图为原运动学分析的配层示例。新版柜体的加工标高见上表。

![双 NERO 水平取盘工作空间与层板高度](sim_reports/workspace_height_map.svg)
