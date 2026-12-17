# 廠房熱流數位孿生原型

> **領域分類**：熱傳 ｜ **技術標籤**：`Passive Scalar` `D2Q9 LBM`

結合流場與被動溫度純量傳輸，觀察發熱機櫃周圍的對流冷卻與熱點擴散。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=thermal&embed=1" %}
CAVEDU Physical AI Playground — 廠房熱流數位孿生原型
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=thermal](https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=thermal)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=thermal&embed=1`

## 核心技術與物理原理

結合 D2Q9 速度場與被動溫度純量對流擴散，展示送風速度、熱源強度與氣流路徑如何決定工業廠房的熱點分布與散熱效率。

- D2Q9 LBM 流場耦合
- 被動純量對流擴散方程
- 熱源熱點與冷風帶走機制
- 廠房熱管理可視化

## 動手操作與課堂觀察題

1. 觀察與調整：**熱源強度與平均溫度**，記錄參數變化前後的指標差異。
2. 觀察與調整：**送風口數與熱點位置**，記錄參數變化前後的指標差異。
3. 觀察與調整：**送風溫度基準的影響**，記錄參數變化前後的指標差異。
4. 觀察與調整：**入口速度與熱量帶走速度**，記錄參數變化前後的指標差異。
5. 觀察與調整：**左右送風側的差異**，記錄參數變化前後的指標差異。
6. 觀察與調整：**溫度純量顯示判讀**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [A Novel Thermal Model for the Lattice Boltzmann Method in Incompressible Limit](https://doi.org/10.1006/jcph.1998.6057) — *He, Chen & Doolen · J. Comput. Phys. 1998*
- [Numerical Heat Transfer and Fluid Flow](https://doi.org/10.1201/9781482234213) — *Suhas V. Patankar · CRC Press 1980*

### 延伸教材與原廠文件
- CAVEDU 教學：[PhysicsNeMo 相關文章搜尋](https://blog.cavedu.com/?s=PhysicsNeMo)
- 原廠文件：[PhysicsNeMo 原廠文件](https://docs.nvidia.com/physicsnemo/latest/)
- [OpenFOAM Heat Transfer Solvers](https://www.openfoam.com/documentation/guides/latest/doc/guide-applications-solvers-heat-transfer.html)
- [NVIDIA PhysicsNeMo (Modulus)](https://developer.nvidia.com/physicsnemo)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `空調優化` | [空調配置比較](hvac.md) | 用一鍵左右送風對照後，前往 AI 智慧工廠觀察多機台排程熱負載。 |
| `WebGPU 3D` | [WebGPU 三維熱傳模擬](thermal3d.md) | 對比二維廠房熱流與 Photo-to-CFD，體驗 GPU 平行數值計算威力。 |
| `數位孿生` | [AI 智慧工廠](factory.md) | 搭配廠房熱流數位孿生與工業機械手臂工作室，完整規劃智慧產線。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（41 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[AIoT 溫度／紅外測溫與風扇散熱控制套件 ↗](https://robotkingdom.com.tw/products/?q=溫度)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=BOSON)
- **實作搭配說明**：搭配 MLX90614 紅外線測溫與風扇模組，打造真實熱流數位孿生。
