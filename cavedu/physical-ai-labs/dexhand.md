# Wonik Allegro 原廠 16-DOF 靈巧手＋手勢遙操作

> **領域分類**：靈巧手操作 ｜ **技術標籤**：`Allegro STL` `MediaPipe 21pt` `Friction Cone`

載入 MuJoCo Menagerie 原廠 Wonik Allegro Hand STL：MediaPipe 21 點即時手指重定向遙操作、自動三軸翻轉與 3D 庫侖摩擦錐視覺化。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/dexterous-hand.html?embed=1" %}
CAVEDU Physical AI Playground — Wonik Allegro 原廠 16-DOF 靈巧手＋手勢遙操作
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/dexterous-hand.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/dexterous-hand.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/dexterous-hand.html?embed=1`

## 核心技術與物理原理

展示多指靈巧手如何透過高自由度指節協作與指尖接觸切換，在無需外部支撐的情況下完成物體旋轉與姿態調整。

- 高自由度靈巧手 (Shadow / Allegro / LEAP)
- 在手操作 (In-Hand Manipulation)
- 力閉合與指尖接觸切換
- 大規模並行 RL 靈巧策略

## 動手操作與課堂觀察題

1. 觀察與調整：**多指力閉合 (Force Closure) 條件**，記錄參數變化前後的指標差異。
2. 觀察與調整：**五指協同在手旋轉物體**，記錄參數變化前後的指標差異。
3. 觀察與調整：**指尖接觸點切換與重抓 (Regrasping)**，記錄參數變化前後的指標差異。
4. 觀察與調整：**高維關節空間控制與肌腱驅動**，記錄參數變化前後的指標差異。
5. 觀察與調整：**視覺-本體感受在手操作策略**，記錄參數變化前後的指標差異。
6. 觀察與調整：**不同物體幾何形狀的泛化能力**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Learning Dexterous In-Hand Manipulation](https://arxiv.org/abs/1808.00177) — *OpenAI et al. · IJRR 2020*
- [Visual Dexterity: In-Hand Reorientation of Novel and Complex Object Shapes](https://arxiv.org/abs/2211.11744) — *Chen et al. · Science Robotics 2023*

### 延伸教材與原廠文件
- CAVEDU 教學：[靈巧手與抓取控制教學](https://blog.cavedu.com/?s=Isaac+Lab)
- 原廠文件：[Isaac Lab 靈巧手操作](https://isaac-sim.github.io/IsaacLab/main/)
- [LEAP Hand Open-Source Dexterous Hand](https://github.com/leap-hand/LEAP_Hand_Sim)
- [MuJoCo Menagerie Shadow Hand](https://github.com/google-deepmind/mujoco_menagerie/tree/main/shadow_hand)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `視觸覺感測` | [GelSight 視觸覺防滑落實驗室](tactile.md) | 搭配 Soft Body 草莓抓取或 Allegro 16-DOF 靈巧手挑戰精細力控。 |
| `手勢控制` | [MediaPipe 手勢遙操作](hand.md) | 直接用 Webcam 手勢操控 16-DOF Allegro 靈巧手或 XLeRobot 雙臂！ |
| `開麥互動` | [4 機器人節拍派對 (SO-101/Go2/MicroDuck)](beat_party.md) | 點進單一機種專屬實驗室（SO-101 / MicroDuck / Go2 / Allegro）深入調參。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[Amazing Hand 開源靈巧手與手掌開發套件 ↗](https://robotkingdom.com.tw/products/?q=Amazing+Hand)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=機械手)
- **實作搭配說明**：開源多自由度機器手掌套件，適合手勢遙操作與靈巧抓取教學。
