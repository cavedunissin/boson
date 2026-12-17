# 機器人學習競技場

> **領域分類**：強化學習 ｜ **技術標籤**：`Q-Learning` `MDP`

在離散網格環境中訓練表格式 Q-learning 控制器，觀察探索率與策略收斂過程。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=learn&embed=1" %}
CAVEDU Physical AI Playground — 機器人學習競技場
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=learn](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=learn)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=learn&embed=1`

## 核心技術與物理原理

展示強化學習代理如何在未知網格環境透過試錯與獎勵訊號更新狀態-動作價值表，直觀呈現學習率與探索率對收斂的影響。

- 表格式 Q-Learning
- 馬可夫決策過程 (MDP)
- ε-Greedy 探索與利用權衡
- 時序差分更新 (TD Learning)

## 動手操作與課堂觀察題

1. 觀察與調整：**學習率與收斂速度**，記錄參數變化前後的指標差異。
2. 觀察與調整：**探索率與累積獎勵**，記錄參數變化前後的指標差異。
3. 觀察與調整：**每影格訓練步數與回合數**，記錄參數變化前後的指標差異。
4. 觀察與調整：**貪婪策略 vs 持續探索**，記錄參數變化前後的指標差異。
5. 觀察與調整：**高探索率下的路徑效率**，記錄參數變化前後的指標差異。
6. 觀察與調整：**學習率過大造成的震盪**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Q-learning](https://doi.org/10.1007/BF00992698) — *Watkins & Dayan · Machine Learning 1992*
- [Proximal Policy Optimization Algorithms (PPO)](https://arxiv.org/abs/1707.06347) — *Schulman et al. · arXiv 2017*

### 延伸教材與原廠文件
- CAVEDU 教學：[SO-101 虛實整合課程](https://blog.cavedu.com/2026/04/25/nvidia-so101-sim2real/)
- 原廠文件：[Isaac Lab 強化學習](https://isaac-sim.github.io/IsaacLab/main/source/concepts/reinforcement_learning.html)
- [Sutton & Barto: Reinforcement Learning (2nd Ed.)](http://incompleteideas.net/book/the-book-2nd.html)
- [Farama Gymnasium](https://gymnasium.farama.org/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `平行強化學習` | [256 隻小鴨 GPU 平行 RL 牆](parallel_rl.md) | 到 Pollen MicroDuck 單機模擬器用鍵盤 WASD 親自測試抗干擾恢復！ |
| `VLA 模型` | [VLA 視覺語言動作實驗室](vla.md) | 升級到 Gemini Robotics 具身展示廳，或體驗 Skild S1 少樣本 In-Context Learning。 |
| `少樣本適應` | [Skild S1 少樣本 In-Context Learning](incontext.md) | 將情境示範與 UMI 手持採集、VLA 動作區塊結合，比較跨任務遷移能力。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（41 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[NVIDIA Jetson Orin Nano Super AI 學習套件 ↗](https://robotkingdom.com.tw/products/?q=Jetson+Orin)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=AI)
- **實作搭配說明**：從基礎 Q-learning 進階到邊緣端深度強化學習實作。
