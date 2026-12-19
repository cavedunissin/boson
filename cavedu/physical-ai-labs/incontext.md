# Skild S1 風格：In-Context Learning 少樣本適應

> **領域分類**：Foundation Policy ｜ **技術標籤**：`Skild S1` `0/1/3-Shot` `Cross-Attention`

免權重更新（Frozen Backbone）少樣本即時適應：將 1–3 組示範放進 Context Buffer，觀察原廠 SO-101 立即學會顏色反轉、高弧避障與堆疊新規則與 Cross-Attention 權重。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/in-context.html?embed=1" %}
CAVEDU Physical AI Playground — Skild S1 風格：In-Context Learning 少樣本適應
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/in-context.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/in-context.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/in-context.html?embed=1`

## 核心技術與物理原理

展示機器人策略如何在不重新訓練權重的情況下，僅憑數段情境示範即時推斷新任務目標並泛化至未見物體配置。

- In-Context Imitation Learning (ICIL)
- Few-Shot 跨任務提示條件化
- 無權重更新線上快速適應
- 多任務示範檢索與軌跡對齊

## 動手操作與課堂觀察題

1. 觀察與調整：**示範範例數 (K-shot) 與任務成功率**，記錄參數變化前後的指標差異。
2. 觀察與調整：**無梯度更新下的新技能快速適應**，記錄參數變化前後的指標差異。
3. 觀察與調整：**示範品質與語意相似度影響**，記錄參數變化前後的指標差異。
4. 觀察與調整：**跨物體外觀與空間位置的泛化**，記錄參數變化前後的指標差異。
5. 觀察與調整：**情境視窗長度與動作一致性**，記錄參數變化前後的指標差異。
6. 觀察與調整：**提示示範 vs 微調 (Fine-tuning) 比較**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Keypoint Action Tokens Enable In-Context Imitation Learning in Robotics (KAT)](https://arxiv.org/abs/2403.19578) — *Di Palo & Johns · RSS 2024*
- [In-Context Imitation Learning via Next-Token Prediction (ICRT)](https://arxiv.org/abs/2408.15980) — *Fu et al. · arXiv 2024*

### 延伸教材與原廠文件
- CAVEDU 教學：[Foundation Policy 與模仿學習](https://blog.cavedu.com/?s=VLA)
- 原廠文件：[Skild AI S1 In-Context Learning](https://skild.ai/blogs/s1)
- [ICRT Project Page](https://icrt.dev/)
- [Open X-Embodiment Dataset](https://robotics-transformer-x.github.io/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `VLA 模型` | [VLA 視覺語言動作實驗室](vla.md) | 升級到 Gemini Robotics 具身展示廳，或體驗 Skild S1 少樣本 In-Context Learning。 |
| `示範採集` | [UMI 手持夾爪資料蒐集](umi.md) | 將採集到的示範資料帶入 Skild S1 In-Context Learning 或 LeIsaac 評估策略。 |
| `具身 VLM` | [Gemini Robotics 具身推理展示廳](gemini.md) | 對比 Meta V-JEPA 2 × NVIDIA Cosmos 世界模型與 Skild S1 少樣本適應！ |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[SO-ARM101 少樣本模仿學習實驗套件 ↗](https://robotkingdom.com.tw/product/woworobo-so-arm101-ai-arm-kit-pro-3d-assembly/)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=so-arm)
- **實作搭配說明**：實際測試 In-Context Few-Shot 跨任務適應與策略遷移。
