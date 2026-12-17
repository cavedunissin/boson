# CFD 氣流模擬

> **領域分類**：流體力學 ｜ **技術標籤**：`D2Q9 LBM` `CPU Solver`

以 D2Q9 格子波茲曼法求解二維流場，觀察流道導流板與設備周圍的流速分布。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=air&embed=1" %}
CAVEDU Physical AI Playground — CFD 氣流模擬
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=air](https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=air)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=air&embed=1`

## 核心技術與物理原理

展示 D2Q9 格子波茲曼法如何透過微觀粒子分布函數的碰撞與遷移，在瀏覽器即時求解不可壓縮流體繞流與導流板偏折。

- D2Q9 格子波茲曼法 (LBM)
- BGK 碰撞鬆弛近似
- 導流板邊界反彈 (Bounce-Back)
- 即時二維不可壓縮流場

## 動手操作與課堂觀察題

1. 觀察與調整：**入口速度與流速分布**，記錄參數變化前後的指標差異。
2. 觀察與調整：**運動黏度與流場平滑度**，記錄參數變化前後的指標差異。
3. 觀察與調整：**導流板周圍的偏折**，記錄參數變化前後的指標差異。
4. 觀察與調整：**送風口數與覆蓋範圍**，記錄參數變化前後的指標差異。
5. 觀察與調整：**網格解析度與細節**，記錄參數變化前後的指標差異。
6. 觀察與調整：**流速顯示 vs 溫度純量顯示**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Lattice Boltzmann Method for Fluid Flows](https://doi.org/10.1146/annurev.fluid.30.1.329) — *Chen & Doolen · Annual Review of Fluid Mechanics 1998*
- [The Lattice Boltzmann Method: Principles and Practice](https://doi.org/10.1007/978-3-319-44649-3) — *Krüger et al. · Springer 2017*

### 延伸教材與原廠文件
- CAVEDU 教學：[PhysicsNeMo 相關文章搜尋](https://blog.cavedu.com/?s=PhysicsNeMo)
- 原廠文件：[PhysicsNeMo 原廠文件](https://docs.nvidia.com/physicsnemo/latest/)
- [OpenLB Open-Source LBM](https://www.openlb.net/)
- [Palabos LBM Library](https://palabos.unige.ch/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `熱流模擬` | [廠房熱流數位孿生原型](thermal.md) | 升級到 WebGPU 三維熱傳模擬，體驗真正三維空間的熱擴散與對流！ |
| `風洞實驗` | [虛擬風洞尾流觀測](wind.md) | 拍一張物體照片丟進 Photo-to-CFD，立刻生成你的專屬虛擬風洞。 |
| `影像轉 CFD` | [Photo-to-CFD 照片到虛擬風洞](photo.md) | 也可以挑戰 3D 資產的 NVIDIA 5-Step SimReady 管線，把模型變成機器人資產。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（41 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[溫溼度／氣壓／風速環境感測與開發板套件 ↗](https://robotkingdom.com.tw/products/?q=溫溼度)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=感測器)
- **實作搭配說明**：將二維流體模擬延伸至真實教室／實驗室氣流與環境監測。
