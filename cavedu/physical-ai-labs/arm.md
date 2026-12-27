# 機械手臂操作實驗

> **領域分類**：運動學 ｜ **技術標籤**：`2-Link IK` `Canvas 2D`

點選工作空間內任意目標，即時求解平面雙連桿逆向運動學與肘部構型切換。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=arm&embed=1" %}
CAVEDU Physical AI Playground — 機械手臂操作實驗
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=arm](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=arm)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=arm&embed=1`

## 核心技術與物理原理

展示機械臂如何透過逆運動學將末端目標座標反推為關節角度，並觀察連桿長度、工作空間邊界與多解構型切換。

- 平面雙連桿解析逆運動學 (IK)
- 工作空間與奇異點分析
- 肘部上下多解切換
- 關節空間與任務空間映射

## 動手操作與課堂觀察題

1. 觀察與調整：**上臂長度與可達範圍**，記錄參數變化前後的指標差異。
2. 觀察與調整：**前臂長度與肘部姿態**，記錄參數變化前後的指標差異。
3. 觀察與調整：**目標點在工作空間邊界內外**，記錄參數變化前後的指標差異。
4. 觀察與調整：**切換肘部方向的兩組 IK 解**，記錄參數變化前後的指標差異。
5. 觀察與調整：**連桿總長與目標誤差**，記錄參數變化前後的指標差異。
6. 觀察與調整：**短連桿造成的不可達區域**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Robotics: Modelling, Planning and Control](https://doi.org/10.1007/978-1-84628-642-1) — *Siciliano et al. · Springer 2009*
- [Introduction to Inverse Kinematics with Jacobian Transpose, Pseudoinverse and Damped Least Squares Methods](https://mathweb.ucsd.edu/~sbuss/ResearchWeb/ikmethods/iksurvey.pdf) — *S. R. Buss · UCSD Survey 2004*

### 延伸教材與原廠文件
- CAVEDU 教學：[CAD／URDF 到 Isaac Sim](https://blog.cavedu.com/2026/11/14/isaac-sim-cad-urdf-physics-pitfalls/)
- 原廠文件：[機械手臂 URDF 至抓取搬運](https://docs.isaacsim.omniverse.nvidia.com/latest/robot_setup_tutorials/tutorial_manipulator_workflow.html)
- [Modern Robotics (Northwestern University)](https://hades.mech.northwestern.edu/index.php/Modern_Robotics)
- [Robotics Toolbox for Python](https://github.com/petercorke/robotics-toolbox-python)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `開源機械臂` | [SO-101 MuJoCo 動力學](so101.md) | 熟悉單臂控制後，挑戰雙臂交接 (Bi-SO-101) 或第一人稱 XLeRobot。 |
| `手勢控制` | [MediaPipe 手勢遙操作](hand.md) | 直接用 Webcam 手勢操控 16-DOF Allegro 靈巧手或 XLeRobot 雙臂！ |
| `工業與協作` | [工業手臂工作室 (UR10e/KUKA/FR3)](industrial_arms.md) | 匯入自己的物件到 NVIDIA 5-Step SimReady 管線，打造物理可抓取資產。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（50 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[RK-MeArm / SO-ARM 開源教育機械手臂 ↗](https://robotkingdom.com.tw/products/?q=機械手臂)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=MeArm)
- **實作搭配說明**：適合課堂入門逆向運動學（IK）與多軸伺服馬達控制的實體手臂。
