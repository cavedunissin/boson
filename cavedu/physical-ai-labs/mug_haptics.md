# 3D 馬克杯擬真力回饋與雙手追蹤工作室

> **領域分類**：視聽力回饋與手勢互動 ｜ **技術標籤**：`Pseudo-Haptics` `MediaPipe 2-Hands` `GLB / USDZ / Photo`

用 Webcam 雙手隔空抓取旋轉 3D 馬克杯！體驗彈簧阻尼重量感、撞擊微震動、接觸壓力光圈與 Web Audio 陶瓷撞擊音效，並支援上傳照片貼圖或拖曳匯入 `.glb` / `.usdz`（無 Webcam 時按住 `Shift + 左鍵` 即可拖曳測試）。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/mug-haptics.html?embed=1" %}
CAVEDU Physical AI Playground — 3D 馬克杯擬真力回饋與雙手追蹤工作室
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/mug-haptics.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/mug-haptics.html)
- **完整前後端原始碼（含 FastAPI Photo-to-3D / USD 轉換）**：[cavedunissin/mug-pseudo-haptics-studio ↗](https://github.com/cavedunissin/mug-pseudo-haptics-studio)

## 核心技術與物理原理

- **MediaPipe 雙手 21 關節 + Z 軸深度估算**：依據手腕（0）與中指根部（9）2D 像素距離變化推算手部前後深度，同步渲染 3D 半透明虛擬機械手。
- **混合式抓取與雙手接力**：捏合大拇指（4）與食指（8）進入 `GRABBED`，同步映射手腕四元數翻轉檢視杯底。
- **擬真視聽力回饋（Pseudo-Haptics）**：
  - **重量感**：彈簧阻尼跟隨延遲（`stiffness / damping`）與速度慣性傾斜。
  - **撞擊震動與陶瓷音效**：碰撞桌面依衝量觸發攝影機指數衰減微震動，並以 Web Audio API 即時合成陶瓷撞擊聲。
  - **接觸壓力光圈**：依指尖穿透深度於接觸點渲染綠→琥珀→紅漸變光圈。

## 延伸閱讀：我還可以做什麼

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `靈巧操作` | [Wonik Allegro 16-DOF 靈巧手](dexhand.md) | 從單純捏合升級到 16 自由度多指靈巧手手勢遙操作。 |
| `視觸覺感測` | [GelSight 視觸覺防滑落實驗室](tactile.md) | 深入觀察接觸力場分佈與防滑落柔順控制。 |
| `SimReady 標準` | [NVIDIA 5-Step SimReady 管線](simready_pipeline.md) | 為匯入的馬克杯或自訂 3D 資產做 CoACD 凸分解與 Drop & Settle 驗證。 |

- 🌐 [回到 Physical AI 互動實驗室總覽](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[Amazing Hand 靈巧手 ／ SO-ARM101 夾取開發套件 ↗](https://robotkingdom.com.tw/products/?q=Amazing+Hand)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=so-arm)
- **實作搭配說明**：將瀏覽器 MediaPipe 手勢追蹤延伸至真實機械手掌與馬克杯抓取實驗。
