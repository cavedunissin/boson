# 空調配置比較

> **領域分類**：工程模擬 ｜ **技術標籤**：`HVAC` `A/B Compare`

在相同初始條件下進行 600 步對照，比較左右送風配置、風口數與死角溫度。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=hvac&embed=1" %}
CAVEDU Physical AI Playground — 空調配置比較
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=hvac](https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=hvac)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=hvac&embed=1`

## 核心技術與物理原理

以相同初始條件同步比較不同送風側與出風口數量配置，直觀評估室內空調氣流死角、短路回流與溫度均勻性。

- 左右送風配置對照實驗
- 溫度死角與混合均勻度
- D2Q9 LBM 熱流耦合
- 室內氣流組織最佳化

## 動手操作與課堂觀察題

1. 觀察與調整：**左側 vs 右側送風比較**，記錄參數變化前後的指標差異。
2. 觀察與調整：**送風口數與溫度死角**，記錄參數變化前後的指標差異。
3. 觀察與調整：**送風溫度與舒適區**，記錄參數變化前後的指標差異。
4. 觀察與調整：**熱源強度下的配置差異**，記錄參數變化前後的指標差異。
5. 觀察與調整：**比較左右送風配置按鈕**，記錄參數變化前後的指標差異。
6. 觀察與調整：**入口速度與混合效果**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Fifty Years of CFD for Room Air Distribution](https://doi.org/10.1016/j.buildenv.2015.02.035) — *Peter V. Nielsen · Building and Environment 2015*
- [Ventilation Performance Prediction for Buildings: A Method Overview and Recent Applications](https://doi.org/10.1016/j.buildenv.2008.05.025) — *Qingyan Chen · Building and Environment 2009*

### 延伸教材與原廠文件
- CAVEDU 教學：[PhysicsNeMo 相關文章搜尋](https://blog.cavedu.com/?s=PhysicsNeMo)
- 原廠文件：[PhysicsNeMo 原廠文件](https://docs.nvidia.com/physicsnemo/latest/)
- [ASHRAE Standards & Guidelines](https://www.ashrae.org/technical-resources/standards-and-guidelines)
- [OpenFOAM Official Site](https://www.openfoam.com/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `熱流模擬` | [廠房熱流數位孿生原型](thermal.md) | 升級到 WebGPU 三維熱傳模擬，體驗真正三維空間的熱擴散與對流！ |
| `WebGPU 3D` | [WebGPU 三維熱傳模擬](thermal3d.md) | 對比二維廠房熱流與 Photo-to-CFD，體驗 GPU 平行數值計算威力。 |
| `流體力學` | [CFD 氣流模擬](air.md) | 切換顯示「溫度純量」進入廠房熱流模式，或挑戰 Photo-to-CFD 照片虛擬風洞。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[智慧空調環境感測（溫溼度 / CO2 / 風扇）套件 ↗](https://robotkingdom.com.tw/products/?q=溫溼度)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=AIoT)
- **實作搭配說明**：量測真實室內溫溼度分佈並驗證空調配置最佳化效果。
