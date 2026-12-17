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

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `數位孿生` | [AI 智慧工廠](factory.md) | 搭配廠房熱流數位孿生與工業機械手臂工作室，完整規劃智慧產線。 |
| `自主導航` | [SLAM 建圖探索](slam.md) | 取得環境地圖後，試試用群體智慧 (Fleet) 讓多台機器人同時避讓穿梭。 |
| `幾何控制` | [3D 四軸無人機穿環競速](quadrotor.md) | 比較群體智慧多機避讓，或進階到 SLAM 建圖探索未知障礙空間。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（41 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[多機協作與自走車群體導航套件 ↗](https://robotkingdom.com.tw/products/?q=自走車)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=ROS2)
- **實作搭配說明**：多台行動機器人協作避障與 ROS 2 多機通訊實戰。
