# SLAM 建圖探索

> **領域分類**：感知 ｜ **技術標籤**：`Occupancy Grid` `Raycasting`

操控機器人探索未知空間，以虛擬測距感測器即時建立二維佔據網格地圖。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=slam&embed=1" %}
CAVEDU Physical AI Playground — SLAM 建圖探索
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=slam](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=slam)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=slam&embed=1`

## 核心技術與物理原理

展示行動機器人如何利用測距射線將未知環境逐步累積為佔據網格地圖，理解感測距離、移動速度與建圖完整度的權衡。

- 佔據網格建圖 (Occupancy Grid)
- 虛擬雷射測距 (Raycasting)
- 貝氏機率網格更新
- 自主探索與障礙繞行

## 動手操作與課堂觀察題

1. 觀察與調整：**移動速度與建圖完整度**，記錄參數變化前後的指標差異。
2. 觀察與調整：**感測距離與已知網格數**，記錄參數變化前後的指標差異。
3. 觀察與調整：**感測距離與佔據網格偵測**，記錄參數變化前後的指標差異。
4. 觀察與調整：**高速移動下的地圖缺口**，記錄參數變化前後的指標差異。
5. 觀察與調整：**清除地圖後重新建圖**，記錄參數變化前後的指標差異。
6. 觀察與調整：**目的地選擇與路徑繞行**，記錄參數變化前後的指標差異。

## 代表論文與官方技術來源

### 代表論文（Key Papers）
- [Using Occupancy Grids for Mobile Robot Perception and Navigation](https://doi.org/10.1109/2.30720) — *Alberto Elfes · IEEE Computer 1989*
- [nvblox: GPU-Accelerated Incremental Signed Distance Field Mapping](https://arxiv.org/abs/2311.00626) — *Millane et al. · ICRA 2024*

### 延伸教材與官方文件
- CAVEDU 教學：[Jetson AMR × ROS 2 建圖與導航](https://blog.cavedu.com/2026/02/12/nvidia-jetson-amr-ros/)
- 官方文件：[Isaac ROS Nvblox 建圖](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_nvblox/index.html)
- [NVIDIA Isaac ROS nvblox](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_nvblox)
- [Probabilistic Robotics (Thrun, Burgard, Fox)](http://www.probabilistic-robotics.org/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)
