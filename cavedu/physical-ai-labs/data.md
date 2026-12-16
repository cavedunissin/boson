# 合成資料工廠

> **領域分類**：電腦視覺 ｜ **技術標籤**：`Synthetic Data` `PNG + JSON`

以隨機種子大量生成場景，一鍵匯出影像與標準二維邊界框（BBox）標註資料。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=data&embed=1" %}
CAVEDU Physical AI Playground — 合成資料工廠
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=data](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=data)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=data&embed=1`

## 核心技術與物理原理

展示如何以固定隨機種子程式化生成帶精準邊界框標註的視覺訓練資料集，奠定感知模型領域隨機化與可重現資料管線基礎。

- 程式化合成資料生成
- Domain Randomization 種子重現
- 自動 2D 邊界框 (BBox) 標註
- JSON 視覺資料集匯出

## 動手操作與課堂觀察題

1. 觀察與調整：**物件數與標註框數量**，記錄參數變化前後的指標差異。
2. 觀察與調整：**隨機種子與場景重現性**，記錄參數變化前後的指標差異。
3. 觀察與調整：**物件多時的標註重疊**，記錄參數變化前後的指標差異。
4. 觀察與調整：**換種子後的類別分布**，記錄參數變化前後的指標差異。
5. 觀察與調整：**匯出 PNG 與 JSON 標註核對**，記錄參數變化前後的指標差異。
6. 觀察與調整：**物件數上限時的遮擋**，記錄參數變化前後的指標差異。

## 代表論文與官方技術來源

### 代表論文（Key Papers）
- [Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World](https://arxiv.org/abs/1703.06907) — *Tobin et al. · IROS 2017*
- [Training Deep Networks with Synthetic Data: Bridging the Reality Gap by Domain Randomization](https://arxiv.org/abs/1804.06516) — *Tremblay et al. · CVPRW 2018*

### 延伸教材與官方文件
- CAVEDU 教學：[NVIDIA Isaac 機器人實作坊](https://blog.cavedu.com/2025/12/22/nvidia-dli-isaac-robotics-workshop/)
- 官方文件：[Isaac Sim Replicator 合成資料](https://docs.isaacsim.omniverse.nvidia.com/latest/replicator_tutorials/index.html)
- [NVIDIA Omniverse Replicator](https://docs.omniverse.nvidia.com/extensions/latest/ext_replicator.html)
- [COCO Dataset Format](https://cocodataset.org/#format-data)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)
