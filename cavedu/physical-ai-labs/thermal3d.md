# WebGPU 三維熱傳

> **領域分類**：科學運算 ｜ **技術標籤**：`WebGPU` `WGSL` `3D Grid`

利用 WebGPU Compute Shader 加速 64×40×24 三維對流擴散計算與互動高度切片檢視。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal3d.html?embed=1" %}
CAVEDU Physical AI Playground — WebGPU 三維熱傳
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal3d.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal3d.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal3d.html?embed=1`

## 核心技術與物理原理

利用 WebGPU Compute Shader 在 GPU 上並行更新三維 64×40×24 溫度純量場，展現瀏覽器端高效能物理場運算潛力。

- WebGPU Compute Shaders (WGSL)
- 三維對流擴散純量場求解
- GPU 並行 3D 網格步進
- 即時高度切片體積檢視

## 動手操作與課堂觀察題

1. 觀察與調整：**高度切片與溫度分布**，記錄參數變化前後的指標差異。
2. 觀察與調整：**熱源強度與熱點擴散**，記錄參數變化前後的指標差異。
3. 觀察與調整：**指定風速與對流方向**，記錄參數變化前後的指標差異。
4. 觀察與調整：**不同切片的溫度差異**，記錄參數變化前後的指標差異。
5. 觀察與調整：**暫停時切換切片觀察**，記錄參數變化前後的指標差異。
6. 觀察與調整：**風速為零時的純擴散**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Stable Fluids](https://doi.org/10.1145/311535.311548) — *Jos Stam · SIGGRAPH 1999*
- [Fast Fluid Dynamics Simulation on the GPU](https://developer.nvidia.com/gpugems/gpugems/part-vi-beyond-triangles/chapter-38-fast-fluid-dynamics-simulation-gpu) — *Mark J. Harris · GPU Gems (NVIDIA) 2004*

### 延伸教材與原廠文件
- CAVEDU 教學：[相關技術文章搜尋](https://blog.cavedu.com/?s=WebGPU)
- 原廠文件：[PhysicsNeMo 原廠文件](https://docs.nvidia.com/physicsnemo/latest/)
- [W3C WebGPU Specification](https://www.w3.org/TR/webgpu/)
- [WebGPU Fundamentals](https://webgpufundamentals.org/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `熱流模擬` | [廠房熱流數位孿生原型](thermal.md) | 升級到 WebGPU 三維熱傳模擬，體驗真正三維空間的熱擴散與對流！ |
| `影像轉 CFD` | [Photo-to-CFD 照片到虛擬風洞](photo.md) | 也可以挑戰 3D 資產的 NVIDIA 5-Step SimReady 管線，把模型變成機器人資產。 |
| `工程求解` | [OpenFOAM 工程案例與 AI 工具鏈](engineering.md) | 將 Reynolds 數估計參數套用到 D2Q9 虛擬風洞或 WebGPU 3D 熱傳驗證。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（41 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[NVIDIA Jetson Orin Super 高效能邊緣運算套件 ↗](https://robotkingdom.com.tw/products/?q=Jetson+Orin+Nano)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=溫度)
- **實作搭配說明**：以高效能 GPU 邊緣平台加速物理計算與即時三維熱場推論。
