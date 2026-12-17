# 工業與協作機械手臂 3D 工作室（UR10e / KUKA / FR3 / ABB）

> **領域分類**：工業機械手臂 ｜ **技術標籤**：`UR10e OBJ` `KUKA iiwa 14` `Franka FR3`

載入 MuJoCo Menagerie 原廠真實 3D 網格：同場比較 Universal Robots UR10e、KUKA LBR iiwa 14、Franka FR3 與 ABB IRB 1200 的工作空間包絡球、6/7-DOF 與載重規格。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/industrial-arms.html?embed=1" %}
CAVEDU Physical AI Playground — 工業與協作機械手臂 3D 工作室（UR10e / KUKA / FR3 / ABB）
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/industrial-arms.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/industrial-arms.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/industrial-arms.html?embed=1`

## 教學情境快速切換（URL 預設參數）

在 GitBook 講義的不同小節中，可直接嵌入以下預設狀態連結：

- **UR10e ＋ Isaac ROS cuMotion 避障對照**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/industrial-arms.html?embed=1&arm=ur10e&cumotion=1`
- **KUKA LBR iiwa 14（7-DOF）**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/industrial-arms.html?embed=1&arm=iiwa14`
- **Franka FR3（7-DOF）**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/industrial-arms.html?embed=1&arm=fr3`

## 核心技術與物理原理

展示工業六軸機械臂如何在密集障礙物與關節動力學限制下，利用並行軌跡最佳化與有號距離場快速生成無碰撞且平滑的運動路徑。

- GPU 加速碰撞避讓規劃 (cuRobo)
- 6-DoF 工業臂逆運動學與軌跡最佳化
- 有號距離場 (SDF) 碰撞檢核
- 時間最優與平滑加速度約束

## 動手操作與課堂觀察題

1. 觀察與調整：**關節空間插值 vs 笛卡兒直線路徑**，記錄參數變化前後的指標差異。
2. 觀察與調整：**障礙物避讓與碰撞幾何體間隙**，記錄參數變化前後的指標差異。
3. 觀察與調整：**奇異點迴避與關節速度／加速度上限**，記錄參數變化前後的指標差異。
4. 觀察與調整：**多軸協同節拍時間 (Cycle Time) 最佳化**，記錄參數變化前後的指標差異。
5. 觀察與調整：**抓取與放置工作單元佈局**，記錄參數變化前後的指標差異。
6. 觀察與調整：**不同負載與臂展工業臂比較**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [cuRobo: Parallelized Collision-Free Minimum-Jerk Robot Motion Generation](https://arxiv.org/abs/2310.17274) — *Sundaralingam et al. · ICRA 2023*
- [CHOMP: Gradient Optimization Techniques for Efficient Motion Planning](https://doi.org/10.1109/ROBOT.2009.5152817) — *Ratliff et al. · ICRA 2009*

### 延伸教材與原廠文件
- CAVEDU 教學：[工業機械手臂與 URDF 教學](https://blog.cavedu.com/2026/11/14/isaac-sim-cad-urdf-physics-pitfalls/)
- 原廠文件：[Google DeepMind MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie)
- [NVIDIA cuRobo](https://curobo.org/)
- [MoveIt 2 Motion Planning Framework](https://moveit.picknik.ai/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `SimReady 標準` | [NVIDIA 5-Step SimReady 管線](simready_pipeline.md) | 把校準好的資產放進 LeIsaac 策略評估或 XLeRobot 居家場景測試抓取！ |
| `開源機械臂` | [SO-101 MuJoCo 動力學](so101.md) | 熟悉單臂控制後，挑戰雙臂交接 (Bi-SO-101) 或第一人稱 XLeRobot。 |
| `數位孿生` | [AI 智慧工廠](factory.md) | 搭配廠房熱流數位孿生與工業機械手臂工作室，完整規劃智慧產線。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（41 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[高自由度工業與協作機械手臂選購專區 ↗](https://robotkingdom.com.tw/products/?q=機械手臂)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=so-arm)
- **實作搭配說明**：從教育型 6-DOF 機械臂進階至工業自動化手臂與夾爪周邊。
