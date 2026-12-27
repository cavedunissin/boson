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

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Implementation of the Pure Pursuit Path Tracking Algorithm](https://www.ri.cmu.edu/publications/implementation-of-the-pure-pursuit-path-tracking-algorithm/) — *R. Craig Coulter · CMU RI 1992*
- [Autonomous Automobile Trajectory Tracking for Off-Road Driving](https://doi.org/10.1109/ACC.2007.4282788) — *Hoffmann et al. · IEEE ACC 2007*

### 延伸教材與原廠文件
- CAVEDU 教學：[Jetson AMR × ROS 2](https://blog.cavedu.com/2026/02/12/nvidia-jetson-amr-ros/)
- 原廠文件：[NVIDIA 自駕模擬](https://developer.nvidia.com/drive/simulation/)
- [CARLA Autonomous Driving Simulator](https://carla.org/)
- [Autoware Open-Source Autonomous Driving](https://github.com/autowarefoundation/autoware)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `自主導航` | [SLAM 建圖探索](slam.md) | 取得環境地圖後，試試用群體智慧 (Fleet) 讓多台機器人同時避讓穿梭。 |
| `多代理協作` | [群體智慧多代理避讓](fleet.md) | 延伸到 AI 智慧工廠排程，比較多機台動態派工與交通壅塞控制。 |
| `物理世界模型` | [World Models (V-JEPA 2 × Cosmos)](world_models.md) | 拖放障礙物測試 3 條平行宇宙後，到 Gemini Robotics 展示廳看多機規劃。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[ROS 2 自走車與視覺循跡開發套件 ↗](https://robotkingdom.com.tw/products/?q=自走車)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=ROS2)
- **實作搭配說明**：搭載馬達驅動與感測器，將模擬器的 Pure Pursuit 轉向控制搬上真實車體。
