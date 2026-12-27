# 無人機飛行實驗

> **領域分類**：PD 控制 ｜ **技術標籤**：`PD Control` `Dynamics`

調整比例與微分增益，觀察垂直飛行器的目標高度追蹤、超越量與穩定時間。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=drone&embed=1" %}
CAVEDU Physical AI Playground — 無人機飛行實驗
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=drone](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=drone)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=drone&embed=1`

## 核心技術與物理原理

展示飛行器高度閉迴路 PD 控制如何平衡上升速度與阻尼抑振，並觀察質量變化與推力上限對穩態誤差與超越量的影響。

- 垂直高度 PD 回授控制
- 推力飽和與空氣阻力
- 暫態響應與超越量分析
- 外力擾動抗干擾回復

## 動手操作與課堂觀察題

1. 觀察與調整：**比例增益與上升速度**，記錄參數變化前後的指標差異。
2. 觀察與調整：**微分增益與超越量**，記錄參數變化前後的指標差異。
3. 觀察與調整：**目標高度與穩定時間**，記錄參數變化前後的指標差異。
4. 觀察與調整：**質量倍率與推力限制**，記錄參數變化前後的指標差異。
5. 觀察與調整：**施加擾動後的回復**，記錄參數變化前後的指標差異。
6. 觀察與調整：**增益過高造成的震盪**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Multirotor Aerial Vehicles: Modeling, Estimation, and Control of Quadrotor](https://doi.org/10.1109/MRA.2012.2206474) — *Mahony, Kumar & Corke · IEEE RAM 2012*
- [Minimum Snap Trajectory Generation and Control for Quadrotors](https://doi.org/10.1109/ICRA.2011.5980409) — *Mellinger & Kumar · ICRA 2011*

### 延伸教材與原廠文件
- CAVEDU 教學：[Isaac Sim 物理設定](https://blog.cavedu.com/2026/11/18/isaac-simready-physics-authoring/)
- 原廠文件：[Isaac Lab 機器人學習框架（延伸）](https://isaac-sim.github.io/IsaacLab/main/)
- [PX4 Autopilot Controller Diagrams](https://docs.px4.io/main/en/flight_stack/controller_diagrams.html)
- [ArduPilot Copter Documentation](https://ardupilot.org/copter/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `幾何控制` | [3D 四軸無人機穿環競速](quadrotor.md) | 比較群體智慧多機避讓，或進階到 SLAM 建圖探索未知障礙空間。 |
| `虛實落差` | [Sim2Real 挑戰](gap.md) | 親眼驗證質量誤差後，前往 World Models 或 LeIsaac 體驗域隨機化。 |
| `自主導航` | [SLAM 建圖探索](slam.md) | 取得環境地圖後，試試用群體智慧 (Fleet) 讓多台機器人同時避讓穿梭。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[無人機與姿態感測（IMU / 超音波 / TOF）模組專區 ↗](https://robotkingdom.com.tw/products/?q=感測器)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=陀螺儀)
- **實作搭配說明**：學習高度控制、PID 調參與六軸姿態感測的必備硬體感測模組。
