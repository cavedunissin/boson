# 3D 四軸無人機風場抗干擾與穿環競速

> **領域分類**：飛行控制 ｜ **技術標籤**：`6-DOF PID` `Crosswind` `Three.js PBR`

6-DOF 四軸無人機串級 PID 飛行模擬：3D 陣風側風粒子干擾、動態馬達推力向量與自動穿過 6 座競速門框軌跡追蹤。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/quadrotor.html?embed=1" %}
CAVEDU Physical AI Playground — 3D 四軸無人機風場抗干擾與穿環競速
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/quadrotor.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/quadrotor.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/quadrotor.html?embed=1`

## 核心技術與物理原理

展示四旋翼飛行器如何利用微分平坦性與 SE(3) 級聯幾何控制，將三維空間航點轉換為四組旋翼推力與姿態力矩指令。

- 6-DoF 四旋翼動力學建模
- SE(3) 幾何追蹤控制
- Minimum-Snap 軌跡最佳化
- 自主無人機視覺導航與競速

## 動手操作與課堂觀察題

1. 觀察與調整：**四馬達推力與力矩混控矩陣**，記錄參數變化前後的指標差異。
2. 觀察與調整：**位置外迴路與姿態內迴路級聯控制**，記錄參數變化前後的指標差異。
3. 觀察與調整：**Minimum-Snap 平滑軌跡追蹤**，記錄參數變化前後的指標差異。
4. 觀察與調整：**側風擾動下的姿態傾角補償**，記錄參數變化前後的指標差異。
5. 觀察與調整：**懸停高度與翻滾／俯仰響應**，記錄參數變化前後的指標差異。
6. 觀察與調整：**高機動航點穿越誤差**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Geometric Tracking Control of a Quadrotor UAV on SE(3)](https://doi.org/10.1109/CDC.2010.5717652) — *Lee, Leok & McClamroch · IEEE CDC 2010*
- [Champion-level drone racing using deep reinforcement learning (Swift)](https://doi.org/10.1038/s41586-023-06419-4) — *Kaufmann et al. · Nature 2023*

### 延伸教材與原廠文件
- CAVEDU 教學：[無人機與飛行控制教學](https://blog.cavedu.com/?s=drone)
- 原廠文件：[Isaac Lab 飛行控制範例](https://isaac-sim.github.io/IsaacLab/main/)
- [UZH RPG Flightmare](https://github.com/uzh-rpg/flightmare)
- [Crazyswarm2 / Crazyflie](https://imrclab.github.io/crazyswarm2/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `PD 定高` | [無人機飛行實驗](drone.md) | 完成 PD 調參後挑戰 3D 四軸無人機風場抗干擾與穿環競速。 |
| `多代理協作` | [群體智慧多代理避讓](fleet.md) | 延伸到 AI 智慧工廠排程，比較多機台動態派工與交通壅塞控制。 |
| `自主導航` | [SLAM 建圖探索](slam.md) | 取得環境地圖後，試試用群體智慧 (Fleet) 讓多台機器人同時避讓穿梭。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[飛控感測（IMU / 氣壓計 / 光流）與無線通訊模組 ↗](https://robotkingdom.com.tw/products/?q=陀螺儀)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=感測器)
- **實作搭配說明**：實作空間姿態估測與抗風干擾演算法的實體感測器選購。
