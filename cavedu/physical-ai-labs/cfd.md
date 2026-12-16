# 🌊 流體與熱傳 CFD（7 Labs）

{% hint style="info" %}
D2Q9 氣流模擬、廠房熱流數位孿生、空調配置、虛擬風洞、OpenFOAM、WebGPU 3D 熱傳與 Photo-to-CFD。 點選下方任一實驗即可在 GitBook 內直接操作 3D 模擬器。
{% endhint %}

| 實驗名稱 | 簡介 | 直接開啟 |
| --- | --- | --- |
| [CFD 氣流模擬](air.md) | 以 D2Q9 格子波茲曼法求解二維流場，觀察流道導流板與設備周圍的流速分布。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=air) |
| [廠房熱流數位孿生原型](thermal.md) | 結合流場與被動溫度純量傳輸，觀察發熱機櫃周圍的對流冷卻與熱點擴散。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=thermal) |
| [空調配置比較](hvac.md) | 在相同初始條件下進行 600 步對照，比較左右送風配置、風口數與死角溫度。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=hvac) |
| [虛擬風洞](wind.md) | 調整入口流速與運動黏度，即時觀察圓柱障礙物周圍的速度場與尾流渦街。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal.html?mode=wind) |
| [OpenFOAM 工程案例與 AI 工具鏈](engineering.md) | 即時計算雷諾數並產出 OpenFOAM 矩形流道案例腳本，銜接真實工程 CFD 與 PhysicsNeMo。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/engineering.html) |
| [WebGPU 三維熱傳](thermal3d.md) | 利用 WebGPU Compute Shader 加速 64×40×24 三維對流擴散計算與互動高度切片檢視。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/thermal3d.html) |
| [Photo-to-CFD 照片到虛擬風洞](photo.md) | 上傳照片擠出輪廓或匯入三維網格，投影至二維虛擬風洞並自動比較多角度尾流表現。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/photo-cfd.html) |

[← 回到 Physical AI 互動實驗室總覽](README.md)
