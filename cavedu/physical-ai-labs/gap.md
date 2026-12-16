# Sim2Real 挑戰

> **領域分類**：穩健控制 ｜ **技術標籤**：`Domain Gap` `Robustness`

對比同一組控制器在不同質量與空氣阻力擾動下的軌跡誤差與穩健性。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=gap&embed=1" %}
CAVEDU Physical AI Playground — Sim2Real 挑戰
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=gap](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=gap)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=gap&embed=1`

## 核心技術與物理原理

以雙系統對照呈現相同控制器在未建模質量或環境差異下的響應分歧，具體說明為何 Physical AI 必須透過領域隨機化縮小 Sim2Real 落差。

- Sim-to-Real 現實落差量化
- 動力學參數擾動 (質量/阻尼)
- 控制器強健性壓力測試
- 雙系統同步軌跡對照

## 動手操作與課堂觀察題

1. 觀察與調整：**質量倍率與系統 B 高度差**，記錄參數變化前後的指標差異。
2. 觀察與調整：**同一 PD 增益的穩健度**，記錄參數變化前後的指標差異。
3. 觀察與調整：**環境差異隨時間的變化**，記錄參數變化前後的指標差異。
4. 觀察與調整：**擾動後兩系統的回復差異**，記錄參數變化前後的指標差異。
5. 觀察與調整：**目標高度與誤差比較**，記錄參數變化前後的指標差異。
6. 觀察與調整：**增益提高是否縮小 Sim2Real 差距**，記錄參數變化前後的指標差異。

## 代表論文與官方技術來源

### 代表論文（Key Papers）
- [Sim-to-Real Transfer of Robotic Control with Dynamics Randomization](https://arxiv.org/abs/1710.06537) — *Peng et al. · ICRA 2018*
- [Sim-to-Real Transfer in Deep Reinforcement Learning for Robotics: a Survey](https://arxiv.org/abs/2009.13303) — *Zhao, Queralta & Westerlund · IEEE SSCI 2020*

### 延伸教材與官方文件
- CAVEDU 教學：[SO-101 Sim-to-Real 實作](https://blog.cavedu.com/2026/11/25/post-1795575330)
- 官方文件：[Isaac Lab Sim2Real 訓練](https://isaac-sim.github.io/IsaacLab/develop/source/policy_deployment/04_reach/reach_policy.html)
- [NVIDIA Isaac Lab](https://isaac-sim.github.io/IsaacLab/)
- [MuJoCo Playground](https://playground.mujoco.org/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)
