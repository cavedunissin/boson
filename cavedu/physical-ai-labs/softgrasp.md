# Interactive Lab #02：Soft Body 草莓抓取

> **領域分類**：柔體物理與控制 ｜ **技術標籤**：`PBD Soft Body` `Three.js` `Q-Learning`

預設抓草莓：六種易損物體 × 五種夾爪近似配置，探索柔體變形、接觸負荷熱圖、力回授與安全夾力搜尋。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/soft-grasping.html?embed=1" %}
CAVEDU Physical AI Playground — Interactive Lab #02：Soft Body 草莓抓取
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/soft-grasping.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/soft-grasping.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/soft-grasping.html?embed=1`

## 教學情境快速切換（URL 預設參數）

在 GitBook 講義的不同小節中，可直接嵌入以下預設狀態連結：

- **OnRobot SG-a 四指柔性爪抓草莓**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/soft-grasping.html?embed=1&target=berry&gripper=onrobot`
- **Robotiq 2F-85 抓雞蛋**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/soft-grasping.html?embed=1&target=egg&gripper=robotiq`
- **Festo Fin Ray 抓氣球**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/soft-grasping.html?embed=1&target=balloon&gripper=festo`

## 核心技術與物理原理

結合位置基礎動力學 (PBD) 變形近似與力回授控制，展示夾爪如何在防滑落與防壓損之間找出易碎柔性物體的安全夾力窗口。

- PBD 質點距離約束變形
- 閉迴路力回授與損傷模型
- 摩擦滑落與安全夾力區間
- Q-Learning 自適應夾力搜尋

## 動手操作與課堂觀察題

1. 觀察與調整：**目標物體材質與安全夾力**，記錄參數變化前後的指標差異。
2. 觀察與調整：**夾爪配置與接觸負荷**，記錄參數變化前後的指標差異。
3. 觀察與調整：**摩擦係數與滑落條件**，記錄參數變化前後的指標差異。
4. 觀察與調整：**力回授 vs 手動開合**，記錄參數變化前後的指標差異。
5. 觀察與調整：**夾力過大的損傷累積**，記錄參數變化前後的指標差異。
6. 觀察與調整：**自動搜尋安全夾力結果**，記錄參數變化前後的指標差異。
7. 觀察與調整：**接觸負荷熱圖判讀**，記錄參數變化前後的指標差異。
8. 觀察與調整：**比較全部夾爪的安全區間**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Position Based Dynamics](https://doi.org/10.1016/j.jvcir.2007.01.005) — *Müller et al. · J. Visual Comm. Image Rep. 2007*
- [Soft Robotic Grippers](https://doi.org/10.1002/adma.201707035) — *Shintake et al. · Advanced Materials 2018*

### 延伸教材與原廠文件
- CAVEDU 教學：[機器人相關教學](https://blog.cavedu.com/?s=robot)
- 原廠文件：[Isaac Lab 延伸學習](https://isaac-sim.github.io/IsaacLab/main/)
- [MuJoCo Deformable Objects](https://mujoco.readthedocs.io/en/stable/modeling.html#deformable-objects)
- [Harvard Soft Robotics Toolkit](https://softroboticstoolkit.com/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `視觸覺感測` | [GelSight 視觸覺防滑落實驗室](tactile.md) | 搭配 Soft Body 草莓抓取或 Allegro 16-DOF 靈巧手挑戰精細力控。 |
| `靈巧操作` | [Wonik Allegro 16-DOF 靈巧手](dexhand.md) | 結合 GelSight 觸覺感測防滑落，或讓 4 台機器人在節拍派對同台演出！ |
| `基礎物理` | [Interactive Lab #01：Physics & Collision](lab01.md) | 用 Rapier3D 與運動學夾爪測試不同摩擦係數下的方塊抓取與堆疊。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[柔體夾爪與靈巧抓取感測套件 ↗](https://robotkingdom.com.tw/products/?q=夾爪)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=機械手臂)
- **實作搭配說明**：探討不同夾持力與軟性接觸下的抓取穩定度。
