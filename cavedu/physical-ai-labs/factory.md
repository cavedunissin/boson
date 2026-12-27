# AI 智慧工廠

> **領域分類**：排程 ｜ **技術標籤**：`Queueing` `Scheduling`

以離散事件佇列模型比較輪詢與最短佇列派工策略在設備故障時的產能影響。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=factory&embed=1" %}
CAVEDU Physical AI Playground — AI 智慧工廠
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=factory](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=factory)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=factory&embed=1`

## 核心技術與物理原理

展示智慧工廠如何運用離散事件模擬評估不同派工策略與機台故障對產線吞吐量、等待佇列與瓶頸轉移的影響。

- 離散事件系統模擬 (DES)
- 派工演算法 (輪詢 vs 最短佇列)
- 工作站故障容錯與瓶頸分析
- 吞吐量與佇列穩定性

## 動手操作與課堂觀察題

1. 觀察與調整：**任務抵達率與佇列長度**，記錄參數變化前後的指標差異。
2. 觀察與調整：**輪詢 vs 最短佇列派工**，記錄參數變化前後的指標差異。
3. 觀察與調整：**工作站 2 故障的產量影響**，記錄參數變化前後的指標差異。
4. 觀察與調整：**抵達率過高時的壅塞**，記錄參數變化前後的指標差異。
5. 觀察與調整：**派工策略與完成任務數**，記錄參數變化前後的指標差異。
6. 觀察與調整：**故障下最短佇列的優勢**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [A Proof for the Queuing Formula: L = λW](https://doi.org/10.1287/opre.9.3.383) — *John D. C. Little · Operations Research 1961*
- [Discrete-Event System Simulation (5th Ed.)](https://www.pearson.com/en-us/subject-catalog/p/discrete-event-system-simulation/P200000003344) — *Banks et al. · Pearson 2010*

### 延伸教材與原廠文件
- CAVEDU 教學：[SimReady 倉儲場景](https://blog.cavedu.com/2026/11/09/simready-central-isaac-sim-tutorial/)
- 原廠文件：[Isaac Sim 場景式合成資料](https://docs.isaacsim.omniverse.nvidia.com/latest/replicator_tutorials/tutorial_replicator_scene_based_sdg.html)
- [SimPy Discrete-Event Simulation](https://simpy.readthedocs.io/)
- [NVIDIA Omniverse Industrial Digital Twins](https://www.nvidia.com/en-us/omniverse/solutions/digital-twins/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `熱流模擬` | [廠房熱流數位孿生原型](thermal.md) | 升級到 WebGPU 三維熱傳模擬，體驗真正三維空間的熱擴散與對流！ |
| `工業與協作` | [工業手臂工作室 (UR10e/KUKA/FR3)](industrial_arms.md) | 匯入自己的物件到 NVIDIA 5-Step SimReady 管線，打造物理可抓取資產。 |
| `多代理協作` | [群體智慧多代理避讓](fleet.md) | 延伸到 AI 智慧工廠排程，比較多機台動態派工與交通壅塞控制。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[AIoT 智慧工廠感測與自動控制套件 ↗](https://robotkingdom.com.tw/products/?q=AIoT)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=ROS2)
- **實作搭配說明**：結合 Raspberry Pi Pico W / Arduino 與工業感測器建構智慧產線。
