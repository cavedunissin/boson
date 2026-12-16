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

## 代表論文與官方技術來源

### 代表論文（Key Papers）
- [Approximate Convex Decomposition for 3D Meshes with Collision-Aware Concavity and Tree Search (CoACD)](https://arxiv.org/abs/2205.02961) — *Wei et al. · ACM TOG / SIGGRAPH 2022*
- [Isaac Gym: High Performance GPU-Based Physics Simulation For Robot Learning](https://arxiv.org/abs/2108.10470) — *Makoviychuk et al. · NeurIPS 2021*

### 延伸教材與官方文件
- CAVEDU 教學：[GPT-6 Astra × NVIDIA SimReady 實作教學](https://blog.cavedu.com/2026/11/11/gpt-6-astra-nvidia-simready-tutorial/)
- 官方文件：[NVIDIA 5-Step SimReady Assets Blog](https://developer.nvidia.com/blog/5-steps-to-create-simready-assets-for-robotics-with-frontier-ai-models/)
- [CoACD Official Repository](https://github.com/SarahWeiii/CoACD)
- [OpenUSD Documentation](https://openusd.org/release/index.html)
- [NVIDIA SimReady Specification](https://docs.omniverse.nvidia.com/simready/latest/index.html)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)
