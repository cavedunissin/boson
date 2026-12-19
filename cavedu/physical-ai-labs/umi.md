# UMI 手持夾爪資料蒐集與遙操作實驗室

> **領域分類**：模仿學習與遙操作 ｜ **技術標籤**：`UMI Gripper` `ArUco Fisheye` `MediaPipe 21pt`

Stanford UMI 手持夾爪 3D 實體還原（黃色 TPU 指墊＋復位彈簧＋3 張 ArUco）：即時 115° 廣角腕部魚眼視角、光學夾寬量測、手勢遙操作與示範資料集匯出。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/umi.html?embed=1" %}
CAVEDU Physical AI Playground — UMI 手持夾爪資料蒐集與遙操作實驗室
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/umi.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/umi.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/umi.html?embed=1`

## 核心技術與物理原理

展示 UMI 如何以手持夾爪與魚眼相機在野外收集人類操作示範，並結合 Diffusion Policy 實現跨機械臂本體的零樣本策略遷移。

- Universal Manipulation Interface (UMI)
- Diffusion Policy 擴散動作生成
- 手持式去本體化示範採集
- 相對姿態空間與延遲匹配

## 動手操作與課堂觀察題

1. 觀察與調整：**無機器人本體的手持示範採集**，記錄參數變化前後的指標差異。
2. 觀察與調整：**腕部廣角相機與側鏡立體視角**，記錄參數變化前後的指標差異。
3. 觀察與調整：**相對末端軌跡 (Relative Action) 表示**，記錄參數變化前後的指標差異。
4. 觀察與調整：**擴散策略 (Diffusion Policy) 多模態動作分布**，記錄參數變化前後的指標差異。
5. 觀察與調整：**資料集規模與跨場景零樣本遷移**，記錄參數變化前後的指標差異。
6. 觀察與調整：**延遲補償與動作推論頻率**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Universal Manipulation Interface: In-The-Wild Robot Teaching Without In-The-Wild Robots](https://arxiv.org/abs/2402.10329) — *Chi et al. · RSS 2024*
- [Diffusion Policy: Visuomotor Policy Learning via Action Diffusion](https://arxiv.org/abs/2303.04137) — *Chi et al. · RSS 2023*

### 延伸教材與原廠文件
- CAVEDU 教學：[UMI 與模仿學習資料蒐集](https://blog.cavedu.com/?s=SO-101)
- 原廠文件：[UMI: Universal Manipulation Interface](https://umi-gripper.github.io/)
- [Stanford UMI Official Repo](https://github.com/real-stanford/universal_manipulation_interface)
- [Diffusion Policy Official Repo](https://github.com/real-stanford/diffusion_policy)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `少樣本適應` | [Skild S1 少樣本 In-Context Learning](incontext.md) | 將情境示範與 UMI 手持採集、VLA 動作區塊結合，比較跨任務遷移能力。 |
| `策略評估` | [LeRobot EnvHub × NVIDIA LeIsaac](leisaac.md) | 到 XLeRobot 第一人稱實驗室親自遙操作，或用 World Models 預演失敗案例。 |
| `雙臂協作` | [雙臂協作 (Bi-SO-101) 交接](bimanual.md) | 戴上第一人稱視角，用 MediaPipe 雙手同時遙操作 XLeRobot 完成居家任務。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[SO-ARM101 夾爪與 UMI 資料蒐集實作套件 ↗](https://robotkingdom.com.tw/product/woworobo-so-arm101-ai-arm-kit-pro-3d-assembly/)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=so-arm)
- **實作搭配說明**：結合夾爪硬體與攝影機採集真實示範軌跡，訓練 Diffusion Policy。
