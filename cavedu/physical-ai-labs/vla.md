# VLA 視覺語言動作實驗室

> **領域分類**：Vision-Language-Action ｜ **技術標籤**：`VLA` `Action Chunk` `RGB 224×224`

六模式 VLA 教學沙盒：自然語言指令規劃、Action Chunk 視野、224×224 觀測與遠端 JSON 推論介面。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/vla.html?embed=1" %}
CAVEDU Physical AI Playground — VLA 視覺語言動作實驗室
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/vla.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/vla.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/vla.html?embed=1`

## 核心技術與物理原理

展示 VLA 模型如何以自然語言指令與即時 RGB 影像為輸入，透過 Action Chunking 預測連續多步動作並支援串接外部推理伺服器。

- Vision-Language-Action (VLA) 閉迴路
- Action Chunking 連續動作預測
- 224×224 RGB 視覺觀測管線
- 遠端推理介面 (Remote JSON Adapter)

## 動手操作與課堂觀察題

1. 觀察與調整：**預設任務指令與執行結果**，記錄參數變化前後的指標差異。
2. 觀察與調整：**Action horizon 長度影響**，記錄參數變化前後的指標差異。
3. 觀察與調整：**動作速度與軌跡平滑度**，記錄參數變化前後的指標差異。
4. 觀察與調整：**易損物體（草莓）抓取策略**，記錄參數變化前後的指標差異。
5. 觀察與調整：**單步執行觀察 action chunk**，記錄參數變化前後的指標差異。
6. 觀察與調整：**隨機配置後的任務成功率**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [OpenVLA: An Open-Source Vision-Language-Action Model](https://arxiv.org/abs/2406.09246) — *Kim et al. · CoRL 2024*
- [π0: A Vision-Language-Action Flow Model for General Robot Control](https://arxiv.org/abs/2410.24164) — *Black et al. (Physical Intelligence) · arXiv 2024*
- [RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control](https://arxiv.org/abs/2307.15818) — *Brohan et al. · CoRL 2023*

### 延伸教材與原廠文件
- CAVEDU 教學：[VLA 與機器人學習文章搜尋](https://blog.cavedu.com/?s=VLA)
- 原廠文件：[NVIDIA Isaac GR00T](https://github.com/NVIDIA/Isaac-GR00T)
- [OpenVLA Official Repository](https://github.com/openvla/openvla)
- [Physical Intelligence OpenPI](https://github.com/Physical-Intelligence/openpi)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `具身 VLM` | [Gemini Robotics 具身推理展示廳](gemini.md) | 對比 Meta V-JEPA 2 × NVIDIA Cosmos 世界模型與 Skild S1 少樣本適應！ |
| `少樣本適應` | [Skild S1 少樣本 In-Context Learning](incontext.md) | 將情境示範與 UMI 手持採集、VLA 動作區塊結合，比較跨任務遷移能力。 |
| `物理世界模型` | [World Models (V-JEPA 2 × Cosmos)](world_models.md) | 拖放障礙物測試 3 條平行宇宙後，到 Gemini Robotics 展示廳看多機規劃。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（41 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[SO-ARM101 VLA 視覺語言動作實驗套件 ↗](https://robotkingdom.com.tw/product/woworobo-so-arm101-ai-arm-kit-pro-3d-assembly/)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=so-arm)
- **實作搭配說明**：實作 OpenVLA / LeRobot π0 / SmolVLA 等 VLA 策略真機部署的標準入門手臂。
