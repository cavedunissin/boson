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

## 代表論文與官方技術來源

### 代表論文（Key Papers）
- [MediaPipe Hands: On-device Real-time Hand Tracking](https://arxiv.org/abs/2006.10214) — *Zhang et al. · CVPRW 2020*
- [AnyTeleop: A General Vision-Based Dexterity Robot Teleoperation System](https://arxiv.org/abs/2307.04577) — *Qin et al. · RSS 2023*

### 延伸教材與官方文件
- CAVEDU 教學：[相關技術文章搜尋](https://blog.cavedu.com/?s=SO-101)
- 官方文件：[Isaac Lab 官方文件](https://isaac-sim.github.io/IsaacLab/main/)
- [Google AI Edge MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker)
- [Dex-Retargeting (AnyTeleop)](https://github.com/dexsuite/dex-retargeting)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)
