# MediaPipe 手勢遙操作

> **領域分類**：機器人控制 ｜ **技術標籤**：`MediaPipe` `Teleop` `JSON`

透過本機攝影機手部關鍵點追蹤控制平面機械臂與夾爪，支援軌跡錄製與重播。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/hand.html?embed=1" %}
CAVEDU Physical AI Playground — MediaPipe 手勢遙操作
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/hand.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/hand.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/hand.html?embed=1`

## 核心技術與物理原理

展示純視覺手勢追蹤如何將人類手掌位置與捏合動作即時重定向為機械臂遙操作指令，並錄製結構化示範軌跡。

- MediaPipe 21 點手部關鍵點偵測
- 視覺手勢到末端位置映射
- 拇指食指捏合夾爪控制
- 示範軌跡錄製與 JSON 匯出

## 動手操作與課堂觀察題

1. 觀察與調整：**夾爪開合量與抓取門檻**，記錄參數變化前後的指標差異。
2. 觀察與調整：**滑鼠控制末端位置**，記錄參數變化前後的指標差異。
3. 觀察與調整：**錄製與重播軌跡**，記錄參數變化前後的指標差異。
4. 觀察與調整：**匯出 JSON 的軌跡資料**，記錄參數變化前後的指標差異。
5. 觀察與調整：**夾爪全開 vs 半開抓取**，記錄參數變化前後的指標差異。
6. 觀察與調整：**攝影機手勢 vs 滑鼠操作差異**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [MediaPipe Hands: On-device Real-time Hand Tracking](https://arxiv.org/abs/2006.10214) — *Zhang et al. · CVPRW 2020*
- [AnyTeleop: A General Vision-Based Dexterity Robot Teleoperation System](https://arxiv.org/abs/2307.04577) — *Qin et al. · RSS 2023*

### 延伸教材與原廠文件
- CAVEDU 教學：[相關技術文章搜尋](https://blog.cavedu.com/?s=SO-101)
- 原廠文件：[Isaac Lab 原廠文件](https://isaac-sim.github.io/IsaacLab/main/)
- [Google AI Edge MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker)
- [Dex-Retargeting (AnyTeleop)](https://github.com/dexsuite/dex-retargeting)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `靈巧操作` | [Wonik Allegro 16-DOF 靈巧手](dexhand.md) | 結合 GelSight 觸覺感測防滑落，或讓 4 台機器人在節拍派對同台演出！ |
| `第一人稱雙臂` | [XLeRobot 第一人稱雙手居家互動](xlerobot.md) | 了解背後的 LeRobot EnvHub × LeIsaac 策略評估與真機 WebSocket 串接。 |
| `開源機械臂` | [SO-101 MuJoCo 動力學](so101.md) | 熟悉單臂控制後，挑戰雙臂交接 (Bi-SO-101) 或第一人稱 XLeRobot。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[AI 手勢控制機械手臂入門套件 ↗](https://robotkingdom.com.tw/products/?q=機械手臂)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=so-arm)
- **實作搭配說明**：用電腦攝影機與 MediaPipe 手勢遙操作真實桌面機械手臂。
