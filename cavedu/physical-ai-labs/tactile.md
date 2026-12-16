# GelSight 視觸覺感測與防滑落實驗室

> **領域分類**：觸覺感知與控制 ｜ **技術標籤**：`Photometric Stereo` `Optical Flow` `Anti-Slip`

3D 彈性矽膠指尖壓觸四種表面紋理，即時合成 RGB 光度立體觸覺影像、滑動光流場與閉迴路自動補夾力防滑控制。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/tactile.html?embed=1" %}
CAVEDU Physical AI Playground — GelSight 視觸覺感測與防滑落實驗室
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/tactile.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/tactile.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/tactile.html?embed=1`

## 核心技術與物理原理

展示光學視觸覺感測器如何將彈性體表面的微米級壓痕與剪力位移轉化為高解析度影像，實現精準防滑抓取與接觸感知。

- 光學視觸覺感測器 (GelSight / DIGIT)
- 切向剪力與滑動偵測 (Slip Detection)
- 彈性體形變光流場估測
- 視覺-觸覺跨模態接觸控制

## 動手操作與課堂觀察題

1. 觀察與調整：**法向力與切向剪力分布**，記錄參數變化前後的指標差異。
2. 觀察與調整：**物體滑動 (Slip) 早期偵測**，記錄參數變化前後的指標差異。
3. 觀察與調整：**表面微幾何紋理重建**，記錄參數變化前後的指標差異。
4. 觀察與調整：**閉迴路夾力自適應調整**，記錄參數變化前後的指標差異。
5. 觀察與調整：**高解析度彈性體變形場**，記錄參數變化前後的指標差異。
6. 觀察與調整：**視覺與觸覺多模態融合**，記錄參數變化前後的指標差異。

## 代表論文與官方技術來源

### 代表論文（Key Papers）
- [GelSight: High-Resolution Robot Tactile Sensors for Estimating Geometry and Force](https://doi.org/10.3390/s17122762) — *Yuan, Dong & Adelson · Sensors 2017*
- [DIGIT: A Novel Design for a Low-Cost Compact High-Resolution Tactile Sensor](https://arxiv.org/abs/2005.14679) — *Lambeta et al. · IEEE RA-L 2020*

### 延伸教材與官方文件
- CAVEDU 教學：[機器人感知與感測器教學](https://blog.cavedu.com/?s=robot)
- 官方文件：[Isaac Sim 觸覺與感測器](https://docs.isaacsim.omniverse.nvidia.com/latest/index.html)
- [Meta AI TACTO Tactile Simulator](https://github.com/facebookresearch/tacto)
- [DIGIT Tactile Sensor](https://digit.ml/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)
