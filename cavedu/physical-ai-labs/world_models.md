# World Models 工作室（Meta V-JEPA 2 × NVIDIA Cosmos）

> **領域分類**：世界模型與規劃 ｜ **技術標籤**：`V-JEPA 2` `NVIDIA Cosmos` `Latent CEM`

同台對比兩大世界模型架構：開啟背景雜訊干擾比較 V-JEPA 2 潛在空間 CEM 能量收斂 vs 像素預測崩潰，並體驗 NVIDIA Cosmos 3 條平行宇宙未來預演與評分。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/world-models.html?embed=1" %}
CAVEDU Physical AI Playground — World Models 工作室（Meta V-JEPA 2 × NVIDIA Cosmos）
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/world-models.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/world-models.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/world-models.html?embed=1`

## 教學情境快速切換（URL 預設參數）

在 GitBook 講義的不同小節中，可直接嵌入以下預設狀態連結：

- **Meta V-JEPA 2 ＋ 背景干擾實測**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/world-models.html?embed=1&mode=jepa&distractor=1`
- **NVIDIA Cosmos 平行宇宙 3 條 Rollout 預演**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/world-models.html?embed=1&mode=cosmos`

## 核心技術與物理原理

展示物理世界模型如何從大量影片與動作互動資料學習三維物理規律，並在不接觸實體環境的情況下於潛在或影像空間推演未來狀態。

- 物理世界基礎模型 (Cosmos / V-JEPA 2)
- 動作條件未來狀態預測 (Action-Conditioned Rollout)
- 聯合嵌入預測架構 (JEPA)
- 潛在空間想像規劃與反事實推演

## 動手操作與課堂觀察題

1. 觀察與調整：**動作條件未來影格預測一致性**，記錄參數變化前後的指標差異。
2. 觀察與調整：**長程展開 (Rollout) 下的物理誤差累積**，記錄參數變化前後的指標差異。
3. 觀察與調整：**潛在空間規劃 vs 像素空間生成**，記錄參數變化前後的指標差異。
4. 觀察與調整：**反事實動作推演 (Counterfactual Rollout)**，記錄參數變化前後的指標差異。
5. 觀察與調整：**物體遮擋後的恆常性保持**，記錄參數變化前後的指標差異。
6. 觀察與調整：**世界模型輔助策略評估與資料擴增**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Cosmos World Foundation Model Platform for Physical AI](https://arxiv.org/abs/2501.03575) — *NVIDIA · arXiv 2025*
- [V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning](https://arxiv.org/abs/2506.09985) — *Assran et al. (Meta FAIR) · arXiv 2025*
- [World Models](https://arxiv.org/abs/1803.10122) — *Ha & Schmidhuber · NeurIPS 2018*

### 延伸教材與原廠文件
- CAVEDU 教學：[World Models 與 Physical AI 教學](https://blog.cavedu.com/?s=Cosmos)
- 原廠文件：[NVIDIA Cosmos World Foundation Models](https://www.nvidia.com/en-us/ai/cosmos/)
- [NVIDIA Cosmos](https://github.com/nvidia-cosmos/cosmos-predict1)
- [Meta FAIR V-JEPA 2](https://github.com/facebookresearch/vjepa2)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `具身 VLM` | [Gemini Robotics 具身推理展示廳](gemini.md) | 對比 Meta V-JEPA 2 × NVIDIA Cosmos 世界模型與 Skild S1 少樣本適應！ |
| `平行強化學習` | [256 隻小鴨 GPU 平行 RL 牆](parallel_rl.md) | 到 Pollen MicroDuck 單機模擬器用鍵盤 WASD 親自測試抗干擾恢復！ |
| `虛實落差` | [Sim2Real 挑戰](gap.md) | 親眼驗證質量誤差後，前往 World Models 或 LeIsaac 體驗域隨機化。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[NVIDIA Jetson Orin 邊緣視覺與世界模型開發套件 ↗](https://robotkingdom.com.tw/products/?q=Jetson+Orin)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=攝影機)
- **實作搭配說明**：高速邊緣 AI 平台，支援視覺表徵推論與即時環境預測。
