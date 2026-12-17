# Unitree Go2 官方 3D 步態與抗推擠實驗室

> **領域分類**：四足運動控制 ｜ **技術標籤**：`Unitree Go2 OBJ` `12-DOF IK` `Trot / Bound`

載入 MuJoCo Menagerie 官方 Unitree Go2 3D 網格：切換 Trot / Walk / Bound 步態、斜坡與階梯越障、側向推擠恢復與即時四足接觸相位圖。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/quadruped.html?embed=1" %}
CAVEDU Physical AI Playground — Unitree Go2 官方 3D 步態與抗推擠實驗室
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/quadruped.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/quadruped.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/quadruped.html?embed=1`

## 核心技術與物理原理

展示四足機器人如何協調四肢相位、足端接觸力與軀幹姿態，在不平地形與外力推擠擾動下維持穩定動態行走。

- 四足對角步態 (Trot / Walk)
- 模型預測與全身控制 (MPC / WBC)
- GPU 並行強化學習步態
- 足端接觸力與抗擾動回復

## 動手操作與課堂觀察題

1. 觀察與調整：**對角小跑 (Trot) 步態相位**，記錄參數變化前後的指標差異。
2. 觀察與調整：**速度指令與足端擺動高度**，記錄參數變化前後的指標差異。
3. 觀察與調整：**外力推擠下的姿態回復**，記錄參數變化前後的指標差異。
4. 觀察與調整：**地形坡度與足端摩擦係數**，記錄參數變化前後的指標差異。
5. 觀察與調整：**軀幹高度與穩定裕度**，記錄參數變化前後的指標差異。
6. 觀察與調整：**RL 策略 vs 傳統步態控制器**，記錄參數變化前後的指標差異。

## 代表論文與官方技術來源

### 代表論文（Key Papers）
- [Dynamic Locomotion in the MIT Cheetah 3 Through Convex Model-Predictive Control](https://doi.org/10.1109/IROS.2018.8594448) — *Di Carlo et al. · IROS 2018*
- [Learning Quadrupedal Locomotion over Challenging Terrain](https://arxiv.org/abs/2010.11251) — *Lee et al. · Science Robotics 2020*

### 延伸教材與官方文件
- CAVEDU 教學：[四足機器人與強化學習](https://blog.cavedu.com/?s=Isaac+Lab)
- 官方文件：[Isaac Lab 四足強化學習](https://isaac-sim.github.io/IsaacLab/main/)
- [ETH RSL legged_gym](https://github.com/leggedrobotics/legged_gym)
- [MuJoCo Menagerie Unitree Go2](https://github.com/google-deepmind/mujoco_menagerie/tree/main/unitree_go2)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)

## 延伸閱讀：我還可以做什麼

完成本實驗後，推薦繼續挑戰以下相關互動實驗室（串聯學習路線）：

| 延伸方向 | 推薦實驗室（GitBook 內嵌） | 你可以接著嘗試什麼 |
| --- | --- | --- |
| `具身 VLM` | [Gemini Robotics 具身推理展示廳](gemini.md) | 對比 Meta V-JEPA 2 × NVIDIA Cosmos 世界模型與 Skild S1 少樣本適應！ |
| `開麥互動` | [4 機器人節拍派對 (SO-101/Go2/MicroDuck)](beat_party.md) | 點進單一機種專屬實驗室（SO-101 / MicroDuck / Go2 / Allegro）深入調參。 |
| `人形控制` | [世界級人形展示館 (G1/Apollo/H1)](humanoid_arena.md) | 從全身控制進階到 Gemini Robotics 具身推理與 VLA 視覺語言動作。 |

- 🌐 [回到 Physical AI 互動實驗室總覽（41 Labs）](README.md)

## 🛒 實體硬體與課程套件（RobotKingdom 機器人王國）

- **推薦硬體套件**：[NVIDIA Jetson Orin 邊緣運算與四足機器人周邊 ↗](https://robotkingdom.com.tw/products/?q=Jetson+Orin)
- **更多相關商品**：[前往 RobotKingdom 機器人王國搜尋相關套件 ↗](https://robotkingdom.com.tw/products/?q=ROS2)
- **實作搭配說明**：Jetson Orin Super 與深度攝影機、光達模組，支援四足機器人自主導航與二次開發。
