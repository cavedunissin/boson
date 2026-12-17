# LeRobot EnvHub × NVIDIA LeIsaac 策略評估工作室

> **領域分類**：雲端策略評估 ｜ **技術標籤**：`LeRobot EnvHub` `LeIsaac` `ACT / SmolVLA / GR00T`

搭載原廠 SO-101 3D STL 與 Front/Wrist 即時雙鏡頭：切換 3 種 LeIsaac 任務與 4 種策略（ACT / Diffusion / SmolVLA / GR00T N1.5），一鍵執行 10 回合基準評估與複製 lerobot-eval 指令。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/leisaac-hub.html?embed=1" %}
CAVEDU Physical AI Playground — LeRobot EnvHub × NVIDIA LeIsaac 策略評估工作室
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/leisaac-hub.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/leisaac-hub.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/leisaac-hub.html?embed=1`

## 核心技術與物理原理

展示如何串聯 Hugging Face LeRobot 生態系與 GPU 物理模擬環境，建立從遙操作資料採集、模仿學習訓練到模擬與實機部署的一貫化流程。

- LeRobot × Isaac Lab 整合管線
- 標準化機器人示範資料集格式
- 並行模擬策略評測
- 低成本硬體 Sim-to-Real 閉迴路

## 動手操作與課堂觀察題

1. 觀察與調整：**LeRobot Dataset v2 序列資料結構**，記錄參數變化前後的指標差異。
2. 觀察與調整：**模擬遙操作錄製與自動回放驗證**，記錄參數變化前後的指標差異。
3. 觀察與調整：**視覺領域隨機化 (光影／紋理) 強度**，記錄參數變化前後的指標差異。
4. 觀察與調整：**ACT / Diffusion / SmolVLA 策略跨場景評估**，記錄參數變化前後的指標差異。
5. 觀察與調整：**低成本 SO-101 模擬與實體關節對齊**，記錄參數變化前後的指標差異。
6. 觀察與調整：**資料集回合數與策略泛化曲線**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Orbit: A Unified Simulation Framework for Interactive Robot Learning Environments](https://arxiv.org/abs/2301.04195) — *Mittal et al. · IEEE RA-L 2023*
- [SmolVLA: A Vision-Language-Action Model for Affordable and Efficient Robotics](https://arxiv.org/abs/2506.01844) — *Shukor et al. · arXiv 2025*

### 延伸教材與原廠文件
- CAVEDU 教學：[SO-101 虛實整合與 LeRobot 教學](https://blog.cavedu.com/2026/04/25/nvidia-so101-sim2real/)
- 原廠文件：[HuggingFace LeRobot EnvHub × LeIsaac](https://huggingface.co/docs/lerobot/en/envhub_leisaac)
- [Lightwheel LeIsaac](https://github.com/LightwheelAI/leisaac)
- [Hugging Face LeRobot](https://github.com/huggingface/lerobot)
- [NVIDIA Isaac Lab](https://github.com/isaac-sim/IsaacLab)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `第一人稱雙臂` | [XLeRobot 第一人稱雙手居家互動](xlerobot.md) | 了解背後的 LeRobot EnvHub × LeIsaac 策略評估與真機 WebSocket 串接。 |
| `SimReady 標準` | [NVIDIA 5-Step SimReady 管線](simready_pipeline.md) | 把校準好的資產放進 LeIsaac 策略評估或 XLeRobot 居家場景測試抓取！ |
| `平行強化學習` | [256 隻小鴨 GPU 平行 RL 牆](parallel_rl.md) | 到 Pollen MicroDuck 單機模擬器用鍵盤 WASD 親自測試抗干擾恢復！ |

- 🌐 [回到 Physical AI 互動實驗室總覽（41 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[SO-ARM101 × LeRobot × Isaac Lab 虛實整合套件 ↗](https://robotkingdom.com.tw/product/woworobo-so-arm101-ai-arm-kit-pro-3d-assembly/)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=so-arm)
- **實作搭配說明**：LeIsaac 模擬評估後的 Sim2Real 真機對接硬體首選。
