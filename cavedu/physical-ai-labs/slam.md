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

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `多代理協作` | [群體智慧多代理避讓](fleet.md) | 延伸到 AI 智慧工廠排程，比較多機台動態派工與交通壅塞控制。 |
| `路徑追蹤` | [自主駕駛實驗](drive.md) | 比較純追蹤控制後，進階到 SLAM 建圖或 World Models 障礙閃避。 |
| `幾何控制` | [3D 四軸無人機穿環競速](quadrotor.md) | 比較群體智慧多機避讓，或進階到 SLAM 建圖探索未知障礙空間。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（41 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[RK-ROS2 核心系統 ＋ LiDAR / ZED 2i SLAM 套件 ↗](https://robotkingdom.com.tw/products/?q=ROS2)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=LiDAR)
- **實作搭配說明**：預載 ROS 2 與 Jetson Orin Nano Super，直接開箱實作光達建圖與導航。
