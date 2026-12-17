# NanoOWL × NanoSAM：視覺感知到物理抓取實驗室

> **領域分類**：感知與抓取閉環 ｜ **技術標籤**：`Jetson AI Lab` `NanoOWL` `NanoSAM` `Perception-to-Grasp`

參考 NVIDIA Jetson AI Lab 的 **NanoOWL（開放詞彙物件偵測）** 與 **NanoSAM（即時實例分割）** 工作流，在同一張物理工作桌上直接對比「圖像分類」「2D BBox 偵測」與「Segmentation 像素遮罩」如何決定 SO-101 機械手臂的抓取質心、主軸旋轉角度與障礙物避讓安全膨脹。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/perception-grasp.html?embed=1" %}
CAVEDU Physical AI Playground — NanoOWL × NanoSAM 視覺感知到物理抓取實驗室
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/perception-grasp.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/perception-grasp.html)

## 核心技術與 Physical AI 閉環

1. **圖像分類（Classification）**：僅辨識物體屬性（如草莓 vs 積木），無法輸出空間座標，手臂無法伸手抓取。
2. **NanoOWL（Open-Vocabulary Detection）**：可輸入任意自然語言提示詞（如 `strawberry, mug, cube`）並調整信心閾值，輸出 2D Bounding Box（但對斜放物體缺乏旋轉角估測）。
3. **NanoSAM（Instance Segmentation）**：點擊物體即可產生像素級遮罩，並推算 **PCA 主軸旋轉角** 與 **障礙物遮罩膨脹安全距離（Safety Dilation）**，讓 SO-101 精準對準抓取並避開警告三角錐。

## 延伸閱讀：我還可以做什麼

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `開源機械臂` | [SO-101 MuJoCo 動力學](so101.md) | 進入完整 MuJoCo 物理引擎測試 SO-101 六軸動力學與手勢控制。 |
| `VLA 模型` | [VLA 視覺語言動作實驗室](vla.md) | 觀察端到端 VLA 如何直接從 RGB 觀測生成 Action Chunk。 |
| `具身 VLM` | [Gemini Robotics 具身推理 3D 展示廳](gemini.md) | 體驗多步驟具身規劃與動態拖放物體抓取。 |

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[NVIDIA Jetson Orin Nano Super ＋ SO-ARM101 邊緣視覺抓取套件 ↗](https://robotkingdom.com.tw/products/?q=Jetson+Orin)
- **對應機械手臂**：[WOWOROBO SO-ARM101 AI 機械手臂實驗 PRO 套件 ↗](https://robotkingdom.com.tw/product/woworobo-so-arm101-ai-arm-kit-pro-3d-assembly/)
- **實作搭配說明**：在 Jetson Orin Nano Super 上實機運行 Jetson AI Lab 的 NanoOWL 與 NanoSAM 容器，並透過 SO-ARM101 完成真實桌面抓取閉環。

- 🌐 [回到 Physical AI 互動實驗室總覽](README.md)
