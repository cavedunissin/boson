# NVIDIA 5-Step SimReady 資產自動化管線

> **領域分類**：SimReady 資產管線 ｜ **技術標籤**：`CoACD Collision` `OpenUSD .usda` `MJCF .xml`

互動體驗 NVIDIA 5 步驟前沿 AI 資產自動化：生成網格 → 尺度對齊 → CoACD 凸包碰撞分解 → PBR 與物理參數 → 落體驗證並一鍵匯出 OpenUSD 與 MuJoCo XML。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/simready-pipeline.html?embed=1" %}
CAVEDU Physical AI Playground — NVIDIA 5-Step SimReady 資產自動化管線
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/simready-pipeline.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/simready-pipeline.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/simready-pipeline.html?embed=1`

## 核心技術與物理原理

展示如何將原始 3D CAD 或掃描網格轉換為可直接投入物理模擬的 SimReady 資產，涵蓋凸分解碰撞體、慣性參數校準與物理審核流程。

- CoACD 碰撞感知凸分解
- OpenUSD / MJCF / URDF 物理標準化
- 慣性張量與質心物理校準
- 自動化 SimReady 資產品質驗證

## 動手操作與課堂觀察題

1. 觀察與調整：**視覺網格與凸分解碰撞體精度權衡**，記錄參數變化前後的指標差異。
2. 觀察與調整：**凹形容器（杯子／盒子）凸分解零件數**，記錄參數變化前後的指標差異。
3. 觀察與調整：**密度、質量與慣性張量自動計算**，記錄參數變化前後的指標差異。
4. 觀察與調整：**關節軸向與限位定義驗證**，記錄參數變化前後的指標差異。
5. 觀察與調整：**PBR 材質與多光環境一致性**，記錄參數變化前後的指標差異。
6. 觀察與調整：**資產靜態與物理掉落審核測試**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Approximate Convex Decomposition for 3D Meshes with Collision-Aware Concavity and Tree Search (CoACD)](https://arxiv.org/abs/2205.02961) — *Wei et al. · ACM TOG / SIGGRAPH 2022*
- [Isaac Gym: High Performance GPU-Based Physics Simulation For Robot Learning](https://arxiv.org/abs/2108.10470) — *Makoviychuk et al. · NeurIPS 2021*

### 延伸教材與原廠文件
- CAVEDU 教學：[GPT-6 Astra × NVIDIA SimReady 實作教學](https://blog.cavedu.com/2026/11/11/gpt-6-astra-nvidia-simready-tutorial/)
- 原廠文件：[NVIDIA 5-Step SimReady Assets Blog](https://developer.nvidia.com/blog/5-steps-to-create-simready-assets-for-robotics-with-frontier-ai-models/)
- [CoACD Official Repository](https://github.com/SarahWeiii/CoACD)
- [OpenUSD Documentation](https://openusd.org/release/index.html)
- [NVIDIA SimReady Specification](https://docs.omniverse.nvidia.com/simready/latest/index.html)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `策略評估` | [LeRobot EnvHub × NVIDIA LeIsaac](leisaac.md) | 到 XLeRobot 第一人稱實驗室親自遙操作，或用 World Models 預演失敗案例。 |
| `工業與協作` | [工業手臂工作室 (UR10e/KUKA/FR3)](industrial_arms.md) | 匯入自己的物件到 NVIDIA 5-Step SimReady 管線，打造物理可抓取資產。 |
| `第一人稱雙臂` | [XLeRobot 第一人稱雙手居家互動](xlerobot.md) | 了解背後的 LeRobot EnvHub × LeIsaac 策略評估與真機 WebSocket 串接。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[SO-ARM101 與邊緣視覺 3D 數位孿生實驗套件 ↗](https://robotkingdom.com.tw/product/woworobo-so-arm101-ai-arm-kit-pro-3d-assembly/)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=Jetson+Orin)
- **實作搭配說明**：為真實硬體場景掃描並建立高物理保真度的 SimReady 3D 資產。
