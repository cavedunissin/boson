# 虛擬風洞

> **領域分類**：流體力學 ｜ **技術標籤**：`Wake Flow` `D2Q9 LBM`

調整入口流速與運動黏度，即時觀察圓柱障礙物周圍的速度場與尾流渦街。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=wind&embed=1" %}
CAVEDU Physical AI Playground — 虛擬風洞
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=wind](https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=wind)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=wind&embed=1`

## 核心技術與物理原理

模擬鈍體圓柱在均勻來流下的邊界層分離與尾流振盪，呈現入口速度與運動黏度變化如何觸發週期性卡門渦街。

- 圓柱繞流與卡門渦街
- D2Q9 LBM 尾流觀測
- 雷諾數與流場穩定性
- 速度虧損與渦度視覺化

## 動手操作與課堂觀察題

1. 觀察與調整：**入口速度與尾流長度**，記錄參數變化前後的指標差異。
2. 觀察與調整：**運動黏度與尾流振盪**，記錄參數變化前後的指標差異。
3. 觀察與調整：**圓柱後方的速度虧損**，記錄參數變化前後的指標差異。
4. 觀察與調整：**網格解析度與尾流細節**，記錄參數變化前後的指標差異。
5. 觀察與調整：**流速顯示判讀尾流**，記錄參數變化前後的指標差異。
6. 觀察與調整：**黏度提高後的流場穩定**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Vortex Dynamics in the Cylinder Wake](https://doi.org/10.1146/annurev.fluid.28.1.477) — *C. H. K. Williamson · Annual Review of Fluid Mechanics 1996*
- [On the Development of Turbulent Wakes from Vortex Streets](https://ntrs.nasa.gov/citations/19930092205) — *Anatol Roshko · NACA Report 1191 (1954)*

### 延伸教材與原廠文件
- CAVEDU 教學：[PhysicsNeMo 相關文章搜尋](https://blog.cavedu.com/?s=PhysicsNeMo)
- 原廠文件：[PhysicsNeMo 原廠文件](https://docs.nvidia.com/physicsnemo/latest/)
- [NASA Glenn Beginner's Guide to Aerodynamics](https://www.grc.nasa.gov/www/k-12/airplane/bga.html)
- [OpenLB Examples](https://www.openlb.net/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `影像轉 CFD` | [Photo-to-CFD 照片到虛擬風洞](photo.md) | 也可以挑戰 3D 資產的 NVIDIA 5-Step SimReady 管線，把模型變成機器人資產。 |
| `工程求解` | [OpenFOAM 工程案例與 AI 工具鏈](engineering.md) | 將 Reynolds 數估計參數套用到 D2Q9 虛擬風洞或 WebGPU 3D 熱傳驗證。 |
| `流體力學` | [CFD 氣流模擬](air.md) | 切換顯示「溫度純量」進入廠房熱流模式，或挑戰 Photo-to-CFD 照片虛擬風洞。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[BOSON 與 Arduino 氣壓／流速感測實作套件 ↗](https://robotkingdom.com.tw/products/?q=BOSON)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=感測器)
- **實作搭配說明**：從虛擬風洞尾流觀測延伸到實體感測數據採集。
