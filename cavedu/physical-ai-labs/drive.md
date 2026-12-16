# 自主駕駛實驗

> **領域分類**：控制 ｜ **技術標籤**：`Path Tracking` `AEB`

模擬彎道車道追蹤、轉向增益調整與前方障礙物距離煞車控制。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=drive&embed=1" %}
CAVEDU Physical AI Playground — 自主駕駛實驗
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=drive](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=drive)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=drive&embed=1`

## 核心技術與物理原理

展示自駕車如何同時協調橫向轉向追蹤與縱向煞停控制，並分析轉向增益過低導致切彎或過高引發擺盪的穩定性邊界。

- 橫向路徑追蹤控制
- 比例轉向增益與穩態誤差
- 前向障礙物距離煞車
- 縱向與橫向耦合控制

## 動手操作與課堂觀察題

1. 觀察與調整：**目標速度與煞停距離**，記錄參數變化前後的指標差異。
2. 觀察與調整：**轉向增益與橫向誤差**，記錄參數變化前後的指標差異。
3. 觀察與調整：**移動障礙物後的減速反應**，記錄參數變化前後的指標差異。
4. 觀察與調整：**高速下的彎道追蹤**，記錄參數變化前後的指標差異。
5. 觀察與調整：**增益過低的切彎**，記錄參數變化前後的指標差異。
6. 觀察與調整：**增益過高的左右擺盪**，記錄參數變化前後的指標差異。

## 代表論文與官方技術來源

### 代表論文（Key Papers）
- [Implementation of the Pure Pursuit Path Tracking Algorithm](https://www.ri.cmu.edu/publications/implementation-of-the-pure-pursuit-path-tracking-algorithm/) — *R. Craig Coulter · CMU RI 1992*
- [Autonomous Automobile Trajectory Tracking for Off-Road Driving](https://doi.org/10.1109/ACC.2007.4282788) — *Hoffmann et al. · IEEE ACC 2007*

### 延伸教材與官方文件
- CAVEDU 教學：[Jetson AMR × ROS 2](https://blog.cavedu.com/2026/02/12/nvidia-jetson-amr-ros/)
- 官方文件：[NVIDIA 自駕模擬](https://developer.nvidia.com/drive/simulation/)
- [CARLA Autonomous Driving Simulator](https://carla.org/)
- [Autoware Open-Source Autonomous Driving](https://github.com/autowarefoundation/autoware)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)
