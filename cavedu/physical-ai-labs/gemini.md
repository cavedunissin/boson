# Gemini Robotics 具身推理 3D 展示廳

> **領域分類**：Embodied AI Showroom ｜ **技術標籤**：`Cross-Embodiment` `Embodied Reasoning` `BYOK Gemini API`

DeepMind Gemini Robotics 風格展示廳：同一舞台切換 SO-101 / Unitree Go2 / Pollen MicroDuck，視覺化 3D 語意框、抓取 Affordance、軌跡點、安全護欄與可選即時 Gemini API。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/gemini-robotics.html?embed=1" %}
CAVEDU Physical AI Playground — Gemini Robotics 具身推理 3D 展示廳
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/gemini-robotics.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/gemini-robotics.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/gemini-robotics.html?embed=1`

## 教學情境快速切換（URL 預設參數）

在 GitBook 講義的不同小節中，可直接嵌入以下預設狀態連結：

- **SO-101 單臂具身推理**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/gemini-robotics.html?embed=1&robot=so101`
- **Unitree Go2 四足導航推理**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/gemini-robotics.html?embed=1&robot=go2`
- **Pollen MicroDuck 雙足探索**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/gemini-robotics.html?embed=1&robot=microduck`

## 核心技術與物理原理

展示多模態具身基礎模型如何將自然語言指令與即時影像結合，進行空間點定位、長程子任務規劃與跨本體機械臂動作生成。

- Gemini Robotics / ER 具身基礎模型
- 空間理解與 3D 指向推理
- 長程任務分解與視覺自我修正
- 通用跨本體 (Cross-Embodiment) 控制

## 動手操作與課堂觀察題

1. 觀察與調整：**開放詞彙自然語言指令理解**，記錄參數變化前後的指標差異。
2. 觀察與調整：**2D/3D 空間點定位與抓取點推理**，記錄參數變化前後的指標差異。
3. 觀察與調整：**長程多步驟任務拆解與錯誤復原**，記錄參數變化前後的指標差異。
4. 觀察與調整：**未見過物體的零樣本泛化**，記錄參數變化前後的指標差異。
5. 觀察與調整：**高層語意規劃與底層動作控制協作**，記錄參數變化前後的指標差異。
6. 觀察與調整：**安全約束與操作邊界檢核**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Gemini Robotics: Bringing AI into the Physical World](https://arxiv.org/abs/2503.20020) — *Gemini Robotics Team (Google DeepMind) · arXiv 2025*
- [PaLM-E: An Embodied Multimodal Language Model](https://arxiv.org/abs/2303.03378) — *Driess et al. · ICML 2023*

### 延伸教材與原廠文件
- CAVEDU 教學：[Gemini 與 Physical AI 教學](https://blog.cavedu.com/?s=Gemini)
- 原廠文件：[Google DeepMind Gemini Robotics](https://deepmind.google/models/gemini-robotics/)
- [Google DeepMind Gemini Robotics](https://deepmind.google/discover/blog/gemini-robotics-brings-ai-into-the-physical-world/)
- [Gemini API Robotics Overview](https://ai.google.dev/gemini-api/docs/robotics-overview)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `物理世界模型` | [World Models (V-JEPA 2 × Cosmos)](world_models.md) | 拖放障礙物測試 3 條平行宇宙後，到 Gemini Robotics 展示廳看多機規劃。 |
| `VLA 模型` | [VLA 視覺語言動作實驗室](vla.md) | 升級到 Gemini Robotics 具身展示廳，或體驗 Skild S1 少樣本 In-Context Learning。 |
| `第一人稱雙臂` | [XLeRobot 第一人稱雙手居家互動](xlerobot.md) | 了解背後的 LeRobot EnvHub × LeIsaac 策略評估與真機 WebSocket 串接。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（41 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[SO-ARM101 AI 手臂 ＋ Jetson Orin 具身推理套件 ↗](https://robotkingdom.com.tw/product/woworobo-so-arm101-ai-arm-kit-pro-3d-assembly/)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=Jetson+Orin)
- **實作搭配說明**：將 Gemini Robotics-ER 空間推理結果直接部署至實體 SO-ARM101 機械臂。
