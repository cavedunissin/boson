# Interactive Lab #01：Physics & Collision

> **領域分類**：物理與碰撞 ｜ **技術標籤**：`Three.js` `Rapier WASM` `Collision`

五種情境動手理解機器人物理與碰撞：Mesh 比較、自由落體、斜面摩擦、夾爪抓取、錯誤 Collider。方塊開 CCD、120 Hz 子步，低摩擦也不穿模。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/lab01.html?embed=1" %}
CAVEDU Physical AI Playground — Interactive Lab #01：Physics & Collision
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/lab01.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab01.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/lab01.html?embed=1`

## 核心技術與物理原理

透過自由落體、斜面庫侖摩擦、夾爪接觸與錯誤 Collider 五組對照實驗，建立對剛體碰撞體與物理子步精度的直覺認識。

- 連續碰撞偵測 (CCD)
- 120 Hz 物理子步進
- Visual Mesh vs Collision Mesh
- 庫侖摩擦與夾爪接觸抓取

## 動手操作與課堂觀察題

1. 觀察與調整：**斜面摩擦 μ 與下滑加速度**，記錄參數變化前後的指標差異。
2. 觀察與調整：**自由落體實測 vs 理論落地時間**，記錄參數變化前後的指標差異。
3. 觀察與調整：**夾爪接觸 μ 與抓取成敗**，記錄參數變化前後的指標差異。
4. 觀察與調整：**錯誤 Collider 形狀與懸空高度**，記錄參數變化前後的指標差異。
5. 觀察與調整：**顯示／隱藏 Collision Mesh 比對**，記錄參數變化前後的指標差異。
6. 觀察與調整：**μ 接近臨界值 0.47 時的靜止條件**，記錄參數變化前後的指標差異。
7. 觀察與調整：**五種形狀的碰撞體線框差異**，記錄參數變化前後的指標差異。
8. 觀察與調整：**放開夾爪後的落回行為**，記錄參數變化前後的指標差異。

## 代表論文與官方技術來源

### 代表論文（Key Papers）
- [Real-Time Collision Detection](https://doi.org/10.1016/B978-1-55860-732-3.X5000-8) — *Christer Ericson · Morgan Kaufmann 2004*
- [MuJoCo: A physics engine for model-based control](https://doi.org/10.1109/IROS.2012.6386109) — *Todorov, Erez & Tassa · IROS 2012*

### 延伸教材與官方文件
- CAVEDU 教學：[CAVEDU Interactive Lab #01 文章](https://blog.cavedu.com/2026/12/10/cavedu-interactive-lab-01-physics-collision/)
- 官方文件：[Isaac Sim 官方文件](https://docs.isaacsim.omniverse.nvidia.com/latest/index.html)
- [Rapier Colliders Documentation](https://rapier.rs/docs/user_guides/javascript/colliders)
- [MuJoCo Contact & Friction Model](https://mujoco.readthedocs.io/en/stable/computation/index.html#contact)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `開源機械臂` | [SO-101 MuJoCo 動力學](so101.md) | 熟悉單臂控制後，挑戰雙臂交接 (Bi-SO-101) 或第一人稱 XLeRobot。 |
| `柔體物理` | [Soft Body 草莓抓取](softgrasp.md) | 結合 GelSight 視觸覺防滑落實驗室，觀察柔體接觸力場分佈。 |
| `SimReady 標準` | [NVIDIA 5-Step SimReady 管線](simready_pipeline.md) | 把校準好的資產放進 LeIsaac 策略評估或 XLeRobot 居家場景測試抓取！ |

- 🌐 [回到 Physical AI 互動實驗室總覽（41 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[BOSON 科學與物理探究電子積木套件 ↗](https://robotkingdom.com.tw/products/?q=BOSON)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=感測器)
- **實作搭配說明**：免焊接隨插即用，適合搭配物理碰撞與基礎機電控制課堂教學。
