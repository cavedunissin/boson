# XLeRobot 第一人稱雙手 SO-101 居家互動實驗室

> **領域分類**：第一人稱雙臂遙操作 ｜ **技術標籤**：`XLeRobot POV` `MediaPipe 2-Hands` `6 Household Tasks`

以 XLeRobot 頭部攝影機第一人稱視角操作兩支原廠 SO-101 機械臂！支援 MediaPipe 雙手同時追蹤，挑戰開冰箱拿飲料、拉抽屜、擦桌面污漬、澆花、摘水果與雙手桌面電子鼓。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/xlerobot.html?embed=1" %}
CAVEDU Physical AI Playground — XLeRobot 第一人稱雙手 SO-101 居家互動實驗室
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/xlerobot.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/xlerobot.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/xlerobot.html?embed=1`

## 核心技術與物理原理

- 技術模組：Three.js PBR、雙原廠 SO-101 STL、MediaPipe 雙手 (numHands=2) 遙操作、第一人稱頭部視角

## 動手操作與課堂觀察題

1. 觀察與調整：**第一人稱頭部攝影機視角與雙臂工作空間**，記錄參數變化前後的指標差異。
2. 觀察與調整：**雙手協作開冰箱門並取出飲料罐**，記錄參數變化前後的指標差異。
3. 觀察與調整：**拉開抽屜與精準取物協調**，記錄參數變化前後的指標差異。
4. 觀察與調整：**擦拭桌面污漬覆蓋率與軌跡規劃**，記錄參數變化前後的指標差異。
5. 觀察與調整：**傾斜澆花壺角度與水滴粒子澆灌**，記錄參數變化前後的指標差異。
6. 觀察與調整：**雙手敲擊桌面電子鼓節奏同步**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 延伸教材與原廠文件
- CAVEDU 教學：[SO-101 雙臂與居家機器人教學](https://blog.cavedu.com/?s=SO-101)
- 原廠文件：[Vector-Wangel XLeRobot & MuJoCo-GS-Web](https://github.com/Vector-Wangel/XLeRobot)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `策略評估` | [LeRobot EnvHub × NVIDIA LeIsaac](leisaac.md) | 到 XLeRobot 第一人稱實驗室親自遙操作，或用 World Models 預演失敗案例。 |
| `示範採集` | [UMI 手持夾爪資料蒐集](umi.md) | 將採集到的示範資料帶入 Skild S1 In-Context Learning 或 LeIsaac 評估策略。 |
| `雙臂協作` | [雙臂協作 (Bi-SO-101) 交接](bimanual.md) | 戴上第一人稱視角，用 MediaPipe 雙手同時遙操作 XLeRobot 完成居家任務。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（41 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[WOWOROBO SO-ARM101 AI 機械手臂實驗 PRO 套件（XLeRobot 雙臂核心） ↗](https://robotkingdom.com.tw/product/woworobo-so-arm101-ai-arm-kit-pro-3d-assembly/)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=so-arm)
- **實作搭配說明**：XLeRobot 開源雙臂居家機器人核心手臂，支援網頁 WebSocket 真機遙操作控制！
