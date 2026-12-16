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

## 代表論文與官方技術來源

### 代表論文（Key Papers）
- [Stable Fluids](https://doi.org/10.1145/311535.311548) — *Jos Stam · SIGGRAPH 1999*
- [Fast Fluid Dynamics Simulation on the GPU](https://developer.nvidia.com/gpugems/gpugems/part-vi-beyond-triangles/chapter-38-fast-fluid-dynamics-simulation-gpu) — *Mark J. Harris · GPU Gems (NVIDIA) 2004*

### 延伸教材與官方文件
- CAVEDU 教學：[相關技術文章搜尋](https://blog.cavedu.com/?s=WebGPU)
- 官方文件：[PhysicsNeMo 官方文件](https://docs.nvidia.com/physicsnemo/latest/)
- [W3C WebGPU Specification](https://www.w3.org/TR/webgpu/)
- [WebGPU Fundamentals](https://webgpufundamentals.org/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)
