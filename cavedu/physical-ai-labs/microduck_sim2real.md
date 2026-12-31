# Microduck｜從行走策略到 Sim-to-Real

> **領域分類**：雙足步態策略與 Sim-to-Real ｜ **技術標籤**：`Microduck` `Sim-to-Real` `MAE + CSV`

免 GPU 離線回放 **20 Hz、8 秒（161 筆資料點）** 的合成步態資料，讓學生在不啟動 Isaac Lab 的情況下先建立對 **策略差異（`baseline` / `untrained` / `robust`）**、**地面摩擦（`normal` / `low`）**、**目標速度（0.10–0.40 m/s）** 與 **額外控制延遲（0–400 ms）** 的量化直覺，並以 **MAE（1–8 s，rows 20..160）** 與 **CSV 匯出／實測疊加** 完成 25 分鐘課堂驗證。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/labs/microduck/index.html?embed=1" %}
CAVEDU Physical AI Playground — Microduck｜從行走策略到 Sim-to-Real
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/labs/microduck/index.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/labs/microduck/index.html)

## 教學與資料邊界聲明

- 預設曲線為瀏覽器端固定公式產生的 **合成步態資料（synthetic）**，用於教學比較與作業匯出，非即時 Isaac Lab GPU 訓練或實機遙測。
- 可透過頁面「匯入 Isaac Lab / 實機 CSV」將真實實驗紀錄疊加至同一張速度追蹤圖。
- 3D 雙足模型授權資訊請見自託管之 Pollen Robotics `assets/microduck/NOTICE.txt`（Apache 2.0），並可搭配 [Pollen MicroDuck 原廠 3D 雙足模擬器](microduck.md) 交互對照。

## 原廠延伸閱讀

- [NVIDIA Isaac Lab — Train a Microduck](https://docs.nvidia.com/learning/physical-ai/getting-started-with-isaac-lab/latest/train-a-microduck/index.html)
- [Isaac Lab v3.1.0 — How-To: train_microduck](https://isaac-sim.github.io/IsaacLab/v3.1.0/source/how-to/train_microduck.html)
- [Hugging Face × NVIDIA — Microduck Isaac Lab Sim-to-Real](https://huggingface.co/blog/nvidia/microduck-isaac-lab-sim-to-real)

## 延伸閱讀：我還可以做什麼

- [Pollen MicroDuck 原廠 3D 雙足模擬器](microduck.md)
- [256 隻小鴨 GPU 平行強化學習視覺牆（Reward Hacking）](parallel_rl.md)
- [Sim2Real 挑戰](gap.md)
- [🛒 NVIDIA Jetson Orin Nano Super & 機器人開發套件（RobotKingdom） ↗](https://robotkingdom.com.tw/products/?q=Jetson+Orin)
