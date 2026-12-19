# Pollen MicroDuck 原廠 3D 雙足模擬器

> **領域分類**：雙足步態與平衡 ｜ **技術標籤**：`Pollen GLB` `Bipedal IK` `CoM / ZMP`

載入 Pollen Robotics 原廠 MicroDuck 3D 網格與運動學結構：WASD 行走轉向、天線與頭部表情、支撐多邊形與「推一下」抗干擾恢復。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/microduck.html?embed=1" %}
CAVEDU Physical AI Playground — Pollen MicroDuck 原廠 3D 雙足模擬器
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/microduck.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/microduck.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/microduck.html?embed=1`

## 教學情境快速切換（URL 預設參數）

在 GitBook 講義的不同小節中，可直接嵌入以下預設狀態連結：

- **鴨眼 POV ＋ 語意分割模式（Isaac Lab 視覺）**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/microduck.html?embed=1&view=head&vision=semantic`
- **深度圖感測模式（Depth Camera）**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/microduck.html?embed=1&view=iso&vision=depth`
- **零件分割模式（Part Segmentation）**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/microduck.html?embed=1&vision=part`

## 核心技術與物理原理

展示受 Disney BDX 啟發的開源迷你雙足機器人如何在 MuJoCo 物理引擎中透過強化學習策略維持動態平衡與步態追蹤。

- 開源迷你雙足機器人 (Open Duck Mini)
- 強化學習步態策略 (RL Locomotion)
- 倒單擺動態平衡
- Sim-to-Real 關節追蹤

## 動手操作與課堂觀察題

1. 觀察與調整：**步態頻率與前進速度**，記錄參數變化前後的指標差異。
2. 觀察與調整：**軀幹俯仰角與平衡穩定性**，記錄參數變化前後的指標差異。
3. 觀察與調整：**地形擾動下的步態回復**，記錄參數變化前後的指標差異。
4. 觀察與調整：**關節阻尼與擺動腿軌跡**，記錄參數變化前後的指標差異。
5. 觀察與調整：**左右轉向偏航控制**，記錄參數變化前後的指標差異。
6. 觀察與調整：**策略推理頻率與 Sim2Real 表現**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Design and Control of a Bipedal Robotic Character](https://arxiv.org/abs/2402.07855) — *Grandia et al. (Disney Research) · ICRA 2024*
- [Learning to Walk in Minutes Using Massively Parallel Deep Reinforcement Learning](https://arxiv.org/abs/2109.11978) — *Rudin et al. · CoRL 2022*

### 延伸教材與原廠文件
- CAVEDU 教學：[雙足與人形機器人教學](https://blog.cavedu.com/?s=robot)
- 原廠文件：[Isaac Lab 雙足步態訓練](https://isaac-sim.github.io/IsaacLab/main/)
- [Open Duck Mini Official Repo](https://github.com/apirrone/Open_Duck_Mini)
- [MuJoCo Playground](https://github.com/google-deepmind/mujoco_playground)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `平行強化學習` | [256 隻小鴨 GPU 平行 RL 牆](parallel_rl.md) | 到 Pollen MicroDuck 單機模擬器用鍵盤 WASD 親自測試抗干擾恢復！ |
| `開麥互動` | [4 機器人節拍派對 (SO-101/Go2/MicroDuck)](beat_party.md) | 點進單一機種專屬實驗室（SO-101 / MicroDuck / Go2 / Allegro）深入調參。 |
| `具身 VLM` | [Gemini Robotics 具身推理展示廳](gemini.md) | 對比 Meta V-JEPA 2 × NVIDIA Cosmos 世界模型與 Skild S1 少樣本適應！ |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[NVIDIA Jetson Orin Nano Super & 機器人開發套件 ↗](https://robotkingdom.com.tw/products/?q=Jetson+Orin)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=伺服馬達)
- **實作搭配說明**：提供 67 TOPS AI 算力與高扭力伺服機，適合雙足機器人與強化學習邊緣部署。
