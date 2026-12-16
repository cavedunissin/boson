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

## 代表論文與官方技術來源

### 代表論文（Key Papers）
- [A Novel Thermal Model for the Lattice Boltzmann Method in Incompressible Limit](https://doi.org/10.1006/jcph.1998.6057) — *He, Chen & Doolen · J. Comput. Phys. 1998*
- [Numerical Heat Transfer and Fluid Flow](https://doi.org/10.1201/9781482234213) — *Suhas V. Patankar · CRC Press 1980*

### 延伸教材與官方文件
- CAVEDU 教學：[PhysicsNeMo 相關文章搜尋](https://blog.cavedu.com/?s=PhysicsNeMo)
- 官方文件：[PhysicsNeMo 官方文件](https://docs.nvidia.com/physicsnemo/latest/)
- [OpenFOAM Heat Transfer Solvers](https://www.openfoam.com/documentation/guides/latest/doc/guide-applications-solvers-heat-transfer.html)
- [NVIDIA PhysicsNeMo (Modulus)](https://developer.nvidia.com/physicsnemo)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)
