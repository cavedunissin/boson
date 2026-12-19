# 256 隻小鴨 GPU 平行強化學習視覺牆（Reward Hacking）

> **領域分類**：大規模平行強化學習 ｜ **技術標籤**：`256 Envs` `Isaac Lab / MJX` `Reward Hacking`

單一畫布同時運行 256 隻平行訓練小鴨：觀察從 Gen 1 集體亂摔演化到 Gen 200 齊步衝刺，並即時調爆獎勵權重親眼目擊集體躺平省電、彈簧腿狂跳等 Reward Hacking 名場面。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/parallel-rl.html?embed=1" %}
CAVEDU Physical AI Playground — 256 隻小鴨 GPU 平行強化學習視覺牆（Reward Hacking）
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/parallel-rl.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/parallel-rl.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/parallel-rl.html?embed=1`

## 教學情境快速切換（URL 預設參數）

在 GitBook 講義的不同小節中，可直接嵌入以下預設狀態連結：

- **健康 PPO 行走（Gen 180）**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/parallel-rl.html?embed=1&preset=healthy&gen=180`
- **Reward Hack #1：集體躺平省電**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/parallel-rl.html?embed=1&preset=flop`
- **Reward Hack #2：彈簧腿原地狂跳**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/parallel-rl.html?embed=1&preset=pogo`
- **Reward Hack #3：螃蟹側滾衝刺**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/parallel-rl.html?embed=1&preset=crab`

## 核心技術與物理原理

- 技術模組：Three.js InstancedMesh (256 Envs)、PPO 平行強化學習概念、Reward Hacking 視覺化

## 動手操作與課堂觀察題

1. 觀察與調整：**256 平行環境與樣本效率加速**，記錄參數變化前後的指標差異。
2. 觀察與調整：**Gen 1 到 Gen 200 的步態收斂過程**，記錄參數變化前後的指標差異。
3. 觀察與調整：**耗能懲罰過高導致集體躺平省電 (Reward Hacking)**，記錄參數變化前後的指標差異。
4. 觀察與調整：**跳躍獎勵過高導致彈簧腿原地刷分**，記錄參數變化前後的指標差異。
5. 觀察與調整：**移除姿態懲罰後的側滾作弊行為**，記錄參數變化前後的指標差異。
6. 觀察與調整：**獎勵權重平衡與健康 PPO 策略**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 延伸教材與原廠文件
- CAVEDU 教學：[Isaac Lab 平行強化學習教學](https://blog.cavedu.com/?s=Isaac+Lab)
- 原廠文件：[NVIDIA Isaac Lab Parallel RL](https://isaac-sim.github.io/IsaacLab/main/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `雙足機器人` | [Pollen MicroDuck 雙足模擬器](microduck.md) | 前往 256 隻小鴨 GPU 平行 RL 牆，親眼看小鴨如何學會走路與 Reward Hacking！ |
| `強化學習入門` | [機器人學習競技場 (Q-learning)](learn.md) | 見識過表格 Q-learning，接著到 256 隻小鴨 GPU 平行 RL 牆看規模化訓練！ |
| `策略評估` | [LeRobot EnvHub × NVIDIA LeIsaac](leisaac.md) | 到 XLeRobot 第一人稱實驗室親自遙操作，或用 World Models 預演失敗案例。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[NVIDIA Jetson Orin Nano Super 開發者套件（67 TOPS） ↗](https://robotkingdom.com.tw/products/?q=Jetson+Orin+Nano)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=Jetson)
- **實作搭配說明**：將平行強化學習訓練完成的輕量化策略（Policy）部署到實體邊緣裝置。
