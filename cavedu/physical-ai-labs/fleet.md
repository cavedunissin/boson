# 群體智慧

> **領域分類**：多代理系統 ｜ **技術標籤**：`Multi-Agent` `Local Avoidance`

探索多台機器人在共享空間中的目標追蹤、局部避讓半徑與壅塞現象。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=fleet&embed=1" %}
CAVEDU Physical AI Playground — 群體智慧
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=fleet](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=fleet)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=fleet&embed=1`

## 核心技術與物理原理

展示多台自主代理如何在無中央全域規劃下透過局部避讓規則協調移動，並觀察高密度車隊中的死鎖與擁塞現象。

- 多代理局部避讓 (Local Avoidance)
- 分散式協調與群聚規則
- 碰撞半徑與交通擁塞
- 多機器人車隊調度

## 動手操作與課堂觀察題

1. 觀察與調整：**機器人速度與完成目標數**，記錄參數變化前後的指標差異。
2. 觀察與調整：**避讓半徑與重疊配對**，記錄參數變化前後的指標差異。
3. 觀察與調整：**避讓半徑過大造成的壅塞**，記錄參數變化前後的指標差異。
4. 觀察與調整：**新增機器人後的交通密度**，記錄參數變化前後的指標差異。
5. 觀察與調整：**速度與避讓的取捨**，記錄參數變化前後的指標差異。
6. 觀察與調整：**局部避讓是否保證無碰撞**，記錄參數變化前後的指標差異。

## 代表論文與官方技術來源

### 代表論文（Key Papers）
- [Flocks, Herds, and Schools: A Distributed Behavioral Model](https://doi.org/10.1145/37401.37406) — *Craig W. Reynolds · SIGGRAPH 1987*
- [Reciprocal n-Body Collision Avoidance (ORCA)](https://doi.org/10.1007/978-3-642-19457-3_1) — *van den Berg et al. · ISRR 2011*

### 延伸教材與官方文件
- CAVEDU 教學：[Jetson AMR × ROS 2](https://blog.cavedu.com/2026/02/12/nvidia-jetson-amr-ros/)
- 官方文件：[Isaac ROS 套件與導航](https://nvidia-isaac-ros.github.io/repositories_and_packages/)
- [RVO2 Library (ORCA)](https://gamma.cs.unc.edu/RVO2/)
- [Open-RMF (Robotics Middleware Framework)](https://github.com/open-rmf/rmf)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)
