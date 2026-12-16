# 雙臂協作（Bi-SO-101 / ALOHA）物體交接

> **領域分類**：雙臂協作操控 ｜ **技術標籤**：`Dual 6-DOF` `Handover` `Three.js PBR`

左右雙臂對向協作工作台：自動編排 Pick → 空中交接 → Place 流程、3D 末端軌跡與即時雙臂安全間距（Clearance）監測。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/bimanual.html?embed=1" %}
CAVEDU Physical AI Playground — 雙臂協作（Bi-SO-101 / ALOHA）物體交接
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/bimanual.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/bimanual.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/bimanual.html?embed=1`

## 核心技術與物理原理

展示雙機械臂如何透過主從遙操作收集示範資料，並結合 Action Chunking 與時序集成克服複合誤差，完成精細雙手協作任務。

- 雙臂協同控制 (Bimanual Manipulation)
- ACT (Action Chunking with Transformers)
- ALOHA 低成本雙臂遙操作
- Temporal Ensembling 時序集成

## 動手操作與課堂觀察題

1. 觀察與調整：**左右臂空間協同與避碰**，記錄參數變化前後的指標差異。
2. 觀察與調整：**雙手交接 (Handover) 時序同步**，記錄參數變化前後的指標差異。
3. 觀察與調整：**Action Chunking 預測長度**，記錄參數變化前後的指標差異。
4. 觀察與調整：**時序集成 (Temporal Ensembling) 平滑度**，記錄參數變化前後的指標差異。
5. 觀察與調整：**非對稱輔助固定與精細操作**，記錄參數變化前後的指標差異。
6. 觀察與調整：**主從遙操作示範資料品質**，記錄參數變化前後的指標差異。

## 代表論文與官方技術來源

### 代表論文（Key Papers）
- [Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware (ALOHA / ACT)](https://arxiv.org/abs/2304.13705) — *Zhao et al. · RSS 2023*
- [Mobile ALOHA: Learning Bimanual Mobile Manipulation with Low-Cost Whole-Body Teleoperation](https://arxiv.org/abs/2401.02117) — *Fu, Zhao & Finn · CoRL 2024*

### 延伸教材與官方文件
- CAVEDU 教學：[SO-101 雙臂與模仿學習](https://blog.cavedu.com/?s=SO-101)
- 官方文件：[Isaac Lab 雙臂操作任務](https://isaac-sim.github.io/IsaacLab/main/)
- [Stanford ALOHA / ACT Repo](https://github.com/tonyzhaozh/act)
- [Hugging Face LeRobot](https://github.com/huggingface/lerobot)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)
