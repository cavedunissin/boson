# 世界級人形機器人展示館（Unitree G1 × Apollo × H1）

> **領域分類**：人形機器人與 VLA ｜ **技術標籤**：`Unitree G1` `Apptronik Apollo` `MPC / Helix / E2E`

載入 MuJoCo Menagerie 原廠真實人形 3D 網格：單一舞台比較 Whole-Body MPC、Helix 雙系統 VLA（7Hz+200Hz）與端到端視覺神經網路控制架構。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/humanoid-arena.html?embed=1" %}
CAVEDU Physical AI Playground — 世界級人形機器人展示館（Unitree G1 × Apollo × H1）
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/humanoid-arena.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/humanoid-arena.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/humanoid-arena.html?embed=1`

## 核心技術與物理原理

展示主流通用人形機器人（如 Unitree G1、Figure Helix、NVIDIA GR00T）在全身平衡、移動與雙手協作操作上的架構差異與評測基準。

- 通用人形全身控制 (Whole-Body Control)
- System 1 / System 2 分層 VLA 架構
- 移動雙臂操作 (Loco-Manipulation)
- 多構型人形基準評測

## 動手操作與課堂觀察題

1. 觀察與調整：**不同人形構型（G1 / H1 / Figure）動力學差異**，記錄參數變化前後的指標差異。
2. 觀察與調整：**全身平衡與上肢抓取耦合干擾**，記錄參數變化前後的指標差異。
3. 觀察與調整：**多階段移動操作基準測試**，記錄參數變化前後的指標差異。
4. 觀察與調整：**跌倒偵測與站起回復能力**，記錄參數變化前後的指標差異。
5. 觀察與調整：**關節力矩上限與能耗比較**，記錄參數變化前後的指標差異。
6. 觀察與調整：**雙系統架構 (System 1 / System 2) 延遲**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [GR00T N1: An Open Foundation Model for Generalist Humanoid Robots](https://arxiv.org/abs/2503.14734) — *NVIDIA GEAR Team · arXiv 2025*
- [OmniH2O: Universal and Dexterous Human-to-Humanoid Whole-Body Teleoperation and Learning](https://arxiv.org/abs/2406.08858) — *He et al. · CoRL 2024*

### 延伸教材與原廠文件
- CAVEDU 教學：[人形機器人與具身 AI 教學](https://blog.cavedu.com/?s=humanoid)
- 原廠文件：[Figure AI / Tesla AI / Boston Dynamics](https://www.figure.ai/)
- [NVIDIA Isaac-GR00T](https://github.com/NVIDIA/Isaac-GR00T)
- [Figure AI Helix](https://www.figure.ai/news/helix)
- [Skild AI](https://www.skild.ai/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `雙足機器人` | [Pollen MicroDuck 雙足模擬器](microduck.md) | 前往 256 隻小鴨 GPU 平行 RL 牆，親眼看小鴨如何學會走路與 Reward Hacking！ |
| `四足機器人` | [Unitree Go2 步態與抗推擠](quadruped.md) | 到 Gemini Robotics 展示廳用自然語言指揮 Go2 繞過三角錐與低姿態穿越。 |
| `具身 VLM` | [Gemini Robotics 具身推理展示廳](gemini.md) | 對比 Meta V-JEPA 2 × NVIDIA Cosmos 世界模型與 Skild S1 少樣本適應！ |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[NVIDIA Jetson Orin 具身 AI 核心開發套件 ↗](https://robotkingdom.com.tw/products/?q=Jetson+Orin)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=機器人)
- **實作搭配說明**：人形機器人與全身控制（WBC）邊緣推論的高算力核心平台。
