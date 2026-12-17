# Sim2Real 挑戰

> **領域分類**：穩健控制 ｜ **技術標籤**：`Domain Gap` `Robustness`

對比同一組控制器在不同質量與空氣阻力擾動下的軌跡誤差與穩健性。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=gap&embed=1" %}
CAVEDU Physical AI Playground — Sim2Real 挑戰
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=gap](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=gap)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=gap&embed=1`

## 核心技術與物理原理

以雙系統對照呈現相同控制器在未建模質量或環境差異下的響應分歧，具體說明為何 Physical AI 必須透過領域隨機化縮小 Sim2Real 落差。

- Sim-to-Real 現實落差量化
- 動力學參數擾動 (質量/阻尼)
- 控制器強健性壓力測試
- 雙系統同步軌跡對照

## 動手操作與課堂觀察題

1. 觀察與調整：**質量倍率與系統 B 高度差**，記錄參數變化前後的指標差異。
2. 觀察與調整：**同一 PD 增益的穩健度**，記錄參數變化前後的指標差異。
3. 觀察與調整：**環境差異隨時間的變化**，記錄參數變化前後的指標差異。
4. 觀察與調整：**擾動後兩系統的回復差異**，記錄參數變化前後的指標差異。
5. 觀察與調整：**目標高度與誤差比較**，記錄參數變化前後的指標差異。
6. 觀察與調整：**增益提高是否縮小 Sim2Real 差距**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Sim-to-Real Transfer of Robotic Control with Dynamics Randomization](https://arxiv.org/abs/1710.06537) — *Peng et al. · ICRA 2018*
- [Sim-to-Real Transfer in Deep Reinforcement Learning for Robotics: a Survey](https://arxiv.org/abs/2009.13303) — *Zhao, Queralta & Westerlund · IEEE SSCI 2020*

### 延伸教材與原廠文件
- CAVEDU 教學：[SO-101 Sim-to-Real 實作](https://blog.cavedu.com/2026/11/25/post-1795575330)
- 原廠文件：[Isaac Lab Sim2Real 訓練](https://isaac-sim.github.io/IsaacLab/develop/source/policy_deployment/04_reach/reach_policy.html)
- [NVIDIA Isaac Lab](https://isaac-sim.github.io/IsaacLab/)
- [MuJoCo Playground](https://playground.mujoco.org/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `SimReady 標準` | [NVIDIA 5-Step SimReady 管線](simready_pipeline.md) | 把校準好的資產放進 LeIsaac 策略評估或 XLeRobot 居家場景測試抓取！ |
| `策略評估` | [LeRobot EnvHub × NVIDIA LeIsaac](leisaac.md) | 到 XLeRobot 第一人稱實驗室親自遙操作，或用 World Models 預演失敗案例。 |
| `物理世界模型` | [World Models (V-JEPA 2 × Cosmos)](world_models.md) | 拖放障礙物測試 3 條平行宇宙後，到 Gemini Robotics 展示廳看多機規劃。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（41 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[Jetson Orin 邊緣運算與實體感測校準套件 ↗](https://robotkingdom.com.tw/products/?q=Jetson+Orin)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=感測器)
- **實作搭配說明**：親手量測實體馬達與感測器誤差，克服 Sim-to-Real 虛實落差。
