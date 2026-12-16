# 文字生成模擬世界

> **領域分類**：生成式模擬 ｜ **技術標籤**：`A*` `Canvas 2D` `USD Export`

輸入中英文描述建立智慧倉庫，即時觀察多台自主移動機器人導航、LiDAR 掃描與動態避障。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/worldforge/index.html?embed=1" %}
CAVEDU Physical AI Playground — 文字生成模擬世界
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/worldforge/index.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/worldforge/index.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/worldforge/index.html?embed=1`

## 核心技術與物理原理

展示如何將自然語言場景描述轉譯為結構化網格地圖，並結合 A* 啟發式搜尋驗證動態障礙物下的可達性與最短路徑。

- A* 啟發式路徑規劃
- Text-to-Scene 規則解析
- 2D 佔據網格環境
- 程式化場景生成

## 動手操作與課堂觀察題

1. 觀察與調整：**倉儲走道與機器人起點**，記錄參數變化前後的指標差異。
2. 觀察與調整：**貨架密度與路徑長度**，記錄參數變化前後的指標差異。
3. 觀察與調整：**新增障礙後是否仍可到達目標**，記錄參數變化前後的指標差異。

## 代表論文與官方技術來源

### 代表論文（Key Papers）
- [A Formal Basis for the Heuristic Determination of Minimum Cost Paths (A*)](https://doi.org/10.1109/TSSC.1968.300136) — *Hart, Nilsson & Raphael · IEEE TSSC 1968*
- [RoboGen: Towards Unleashing Infinite Data for Automated Robot Learning via Generative Simulation](https://arxiv.org/abs/2311.01455) — *Wang et al. · ICML 2024*

### 延伸教材與官方文件
- CAVEDU 教學：[SimReady Central 倉儲場景教學](https://blog.cavedu.com/2026/11/09/simready-central-isaac-sim-tutorial/)
- 官方文件：[Isaac Sim 官方文件](https://docs.isaacsim.omniverse.nvidia.com/latest/index.html)
- [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac/sim)
- [Red Blob Games: A* Pathfinding Guide](https://www.redblobgames.com/pathfinding/a-star/introduction.html)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)
