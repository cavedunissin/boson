# Photo-to-CFD 照片到虛擬風洞

> **領域分類**：旗艦實驗 ｜ **技術標籤**：`Three.js` `GLB/OBJ/STL` `LBM`

上傳照片擠出輪廓或匯入三維網格，投影至二維虛擬風洞並自動比較多角度尾流表現。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/photo-cfd.html?embed=1" %}
CAVEDU Physical AI Playground — Photo-to-CFD 照片到虛擬風洞
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/photo-cfd.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/photo-cfd.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/photo-cfd.html?embed=1`

## 核心技術與物理原理

展示從單張照片或 3D 網格快速建立虛擬風洞測試件的流程，透過攻角旋轉與尾流對照探索幾何外形對氣動阻力的影響。

- 單張影像背景分割與輪廓萃取
- 2D 投影近似三維流場建模
- D2Q9 LBM 氣動尾流分析
- 攻角旋轉對照與 STL 匯出

## 動手操作與課堂觀察題

1. 觀察與調整：**預設形狀與尾流差異**，記錄參數變化前後的指標差異。
2. 觀察與調整：**旋轉角度與流場變化**，記錄參數變化前後的指標差異。
3. 觀察與調整：**入口速度與流速分布**，記錄參數變化前後的指標差異。
4. 觀察與調整：**背景色差門檻與模型品質**，記錄參數變化前後的指標差異。
5. 觀察與調整：**假設厚度與近似模型**，記錄參數變化前後的指標差異。
6. 觀察與調整：**比較角度功能的使用**，記錄參數變化前後的指標差異。

## 代表論文與官方技術來源

### 代表論文（Key Papers）
- [Fundamentals of Aerodynamics (6th Ed.)](https://www.mheducation.com/highered/product/fundamentals-aerodynamics-anderson/M9781259129919.html) — *John D. Anderson · McGraw-Hill 2017*
- [Lattice Boltzmann Method for Fluid Flows](https://doi.org/10.1146/annurev.fluid.30.1.329) — *Chen & Doolen · Annual Review of Fluid Mechanics 1998*

### 延伸教材與官方文件
- CAVEDU 教學：[CFD 相關文章搜尋](https://blog.cavedu.com/?s=CFD)
- 官方文件：[PhysicsNeMo 官方文件](https://docs.nvidia.com/physicsnemo/latest/)
- [Three.js GLTF / OBJ / STL Loaders](https://threejs.org/docs/#examples/en/loaders/GLTFLoader)
- [NASA FoilSim Aerodynamics](https://www.grc.nasa.gov/www/k-12/airplane/foil3.html)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `風洞實驗` | [虛擬風洞尾流觀測](wind.md) | 拍一張物體照片丟進 Photo-to-CFD，立刻生成你的專屬虛擬風洞。 |
| `WebGPU 3D` | [WebGPU 三維熱傳模擬](thermal3d.md) | 對比二維廠房熱流與 Photo-to-CFD，體驗 GPU 平行數值計算威力。 |
| `SimReady 標準` | [NVIDIA 5-Step SimReady 管線](simready_pipeline.md) | 把校準好的資產放進 LeIsaac 策略評估或 XLeRobot 居家場景測試抓取！ |

- 🌐 [回到 Physical AI 互動實驗室總覽（41 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[AI 視覺攝影機與 3D 重建／感測實驗套件 ↗](https://robotkingdom.com.tw/products/?q=攝影機)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=Jetson+Orin)
- **實作搭配說明**：拍攝真實物件輪廓與環境，結合邊緣 AI 進行快速物理分析。
