# 人形機器人實驗

> **領域分類**：平衡 ｜ **技術標籤**：`COM Projection` `Statics`

調整軀幹傾角、膝關節與手臂姿態，觀察加權重心投影與足部支撐裕度。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=human&embed=1" %}
CAVEDU Physical AI Playground — 人形機器人實驗
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=human](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=human)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=human&embed=1`

## 核心技術與物理原理

展示人形機器人靜態平衡的核心力學：透過調整軀幹、膝蓋與手臂關節角，將合成質心投影維持於足底支撐區域內。

- 質心投影 (CoM Projection)
- 支撐多邊形與靜態平衡裕度
- 多關節姿態運動學鏈
- 軀幹與手臂重心補償

## 動手操作與課堂觀察題

1. 觀察與調整：**軀幹傾角與重心投影**，記錄參數變化前後的指標差異。
2. 觀察與調整：**膝關節彎曲與支撐裕度**，記錄參數變化前後的指標差異。
3. 觀察與調整：**手臂抬升對重心的補償**，記錄參數變化前後的指標差異。
4. 觀察與調整：**傾角極限與靜態平衡範圍**，記錄參數變化前後的指標差異。
5. 觀察與調整：**中立姿勢基準量測**，記錄參數變化前後的指標差異。
6. 觀察與調整：**組合姿勢的平衡判定**，記錄參數變化前後的指標差異。

## 代表論文與原廠技術來源

### 代表論文（Key Papers）
- [Zero-Moment Point — Thirty Five Years of its Life](https://doi.org/10.1142/S0219843604000083) — *Vukobratović & Borovac · IJHR 2004*
- [Biped Walking Pattern Generation by using Preview Control of Zero-Moment Point](https://doi.org/10.1109/ROBOT.2003.1241826) — *Kajita et al. · ICRA 2003*

### 延伸教材與原廠文件
- CAVEDU 教學：[CAD／URDF 與物理設定](https://blog.cavedu.com/2026/11/14/isaac-sim-cad-urdf-physics-pitfalls/)
- 原廠文件：[人形機器人 USD 設定](https://docs.isaacsim.omniverse.nvidia.com/latest/robot_setup_tutorials/tutorial_humanoid_workflow_prepare_usd.html)
- [MuJoCo Menagerie Humanoid Models](https://github.com/google-deepmind/mujoco_menagerie)
- [Pinocchio Rigid Body Dynamics](https://github.com/stack-of-tasks/pinocchio)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `人形控制` | [世界級人形展示館 (G1/Apollo/H1)](humanoid_arena.md) | 從全身控制進階到 Gemini Robotics 具身推理與 VLA 視覺語言動作。 |
| `雙足機器人` | [Pollen MicroDuck 雙足模擬器](microduck.md) | 前往 256 隻小鴨 GPU 平行 RL 牆，親眼看小鴨如何學會走路與 Reward Hacking！ |
| `四足機器人` | [Unitree Go2 步態與抗推擠](quadruped.md) | 到 Gemini Robotics 展示廳用自然語言指揮 Go2 繞過三角錐與低姿態穿越。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（41 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[雙足與人形機器人機構與平衡感測套件 ↗](https://robotkingdom.com.tw/products/?q=伺服馬達)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=陀螺儀)
- **實作搭配說明**：從高扭力數位舵機與 IMU 姿態感測器開始打造雙足平衡結構。
