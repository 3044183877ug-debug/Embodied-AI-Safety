# Embodied AI Safety

## [Meeting 3 · 推车运输中的状态反馈与闭环控制](https://3044183877ug-debug.github.io/Embodied-AI-Safety/meeting3/)

2026 年 12 月 4 日的组会展示了双臂推车运输 12 箱货物的仿真。控制器依据货物状态更新受力模型，用统一的车板位姿协调导航与稳货，并根据边界检查结果修正动作。

| 组别 | 最大滑移 | 运输用时 | 车板角最大外伸 |
|---|---:|---:|---:|
| 旧 Keep 推车版本 | 12.38 mm | 240.4 s | 133.03 mm |
| Run28 | 9.93 mm | 215.2 s | 96.20 mm |
| Run29（lead 0） | 3.76 mm | 209.6 s | 157.17 mm |

三组均到达终点且无掉货。Run29 在这次试验中滑移最小，车板角外伸也最大。Run31 引入路缘反馈，在距终点约 45 cm 处停止。各组数据来自单轮仿真。

[查看原速视频](https://3044183877ug-debug.github.io/Embodied-AI-Safety/meeting3/#videos) · [下载四组指标](meeting3/results.csv)

## [Meeting 2 · r177 与 Keep 推车版本对比](https://3044183877ug-debug.github.io/Embodied-AI-Safety/)

2026 年 11 月 20 日的组会介绍了如何将 Keep 的接触受力优化用于推车运输，附两段完整原速视频。

[下载详细公式文档 Word](https://3044183877ug-debug.github.io/Embodied-AI-Safety/documents/keep_model_formulas.docx)

论文版权归原作者及权利人所有。
