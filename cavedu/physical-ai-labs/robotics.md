# 🤖 機器人與控制（21 Labs）

{% hint style="info" %}
SO-101、XLeRobot 第一人稱雙臂、Pollen MicroDuck、Unitree Go2、Allegro 靈巧手、人形機器人與工業機械臂。 點選下方任一實驗即可在 GitBook 內直接操作 3D 模擬器。
{% endhint %}

| 實驗名稱 | 簡介 | 直接開啟 |
| --- | --- | --- |
| [Interactive Lab #01：Physics & Collision](lab01.md) | 五種情境動手理解機器人物理與碰撞：Mesh 比較、自由落體、斜面摩擦、夾爪抓取、錯誤 Collider。方塊開 CCD、120 Hz 子步，低摩擦也不穿模。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab01.html) |
| [機械手臂操作實驗](arm.md) | 點選工作空間內任意目標，即時求解平面雙連桿逆向運動學與肘部構型切換。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=arm) |
| [自主駕駛實驗](drive.md) | 模擬彎道車道追蹤、轉向增益調整與前方障礙物距離煞車控制。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=drive) |
| [人形機器人實驗](human.md) | 調整軀幹傾角、膝關節與手臂姿態，觀察加權重心投影與足部支撐裕度。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=human) |
| [無人機飛行實驗](drone.md) | 調整比例與微分增益，觀察垂直飛行器的目標高度追蹤、超越量與穩定時間。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=drone) |
| [Sim2Real 挑戰](gap.md) | 對比同一組控制器在不同質量與空氣阻力擾動下的軌跡誤差與穩健性。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=gap) |
| [MediaPipe 手勢遙操作](hand.md) | 透過本機攝影機手部關鍵點追蹤控制平面機械臂與夾爪，支援軌跡錄製與重播。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/hand.html) |
| [SO-101 MuJoCo 動力學](so101.md) | 在瀏覽器載入原廠 MuJoCo WASM 與 SO-101 原始 MJCF 模型，支援六軸致動器與手勢映射。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/so101.html) |
| [Interactive Lab #02：Soft Body 草莓抓取](softgrasp.md) | 預設抓草莓：六種易損物體 × 五種夾爪近似配置，探索柔體變形、接觸負荷熱圖、力回授與安全夾力搜尋。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/soft-grasping.html) |
| [Pollen MicroDuck 原廠 3D 雙足模擬器](microduck.md) | 載入 Pollen Robotics 原廠 MicroDuck 3D 網格與運動學結構：WASD 行走轉向、天線與頭部表情、支撐多邊形與「推一下」抗干擾恢復。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/microduck.html) |
| [Unitree Go2 原廠 3D 步態與抗推擠實驗室](quadruped.md) | 載入 MuJoCo Menagerie 原廠 Unitree Go2 3D 網格：切換 Trot / Walk / Bound 步態、斜坡與階梯越障、側向推擠恢復與即時四足接觸相位圖。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/quadruped.html) |
| [雙臂協作（Bi-SO-101 / ALOHA）物體交接](bimanual.md) | 左右雙臂對向協作工作台：自動編排 Pick → 空中交接 → Place 流程、3D 末端軌跡與即時雙臂安全間距（Clearance）監測。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/bimanual.html) |
| [3D 四軸無人機風場抗干擾與穿環競速](quadrotor.md) | 6-DOF 四軸無人機串級 PID 飛行模擬：3D 陣風側風粒子干擾、動態馬達推力向量與自動穿過 6 座競速門框軌跡追蹤。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/quadrotor.html) |
| [Wonik Allegro 原廠 16-DOF 靈巧手＋手勢遙操作](dexhand.md) | 載入 MuJoCo Menagerie 原廠 Wonik Allegro Hand STL：MediaPipe 21 點即時手指重定向遙操作、自動三軸翻轉與 3D 庫侖摩擦錐視覺化。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/dexterous-hand.html) |
| [UMI 手持夾爪資料蒐集與遙操作實驗室](umi.md) | Stanford UMI 手持夾爪 3D 實體還原（黃色 TPU 指墊＋復位彈簧＋3 張 ArUco）：即時 115° 廣角腕部魚眼視角、光學夾寬量測、手勢遙操作與示範資料集匯出。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/umi.html) |
| [世界級人形機器人展示館（Unitree G1 × Apollo × H1）](humanoid_arena.md) | 載入 MuJoCo Menagerie 原廠真實人形 3D 網格：單一舞台比較 Whole-Body MPC、Helix 雙系統 VLA（7Hz+200Hz）與端到端視覺神經網路控制架構。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/humanoid-arena.html) |
| [工業與協作機械手臂 3D 工作室（UR10e / KUKA / FR3 / ABB）](industrial_arms.md) | 載入 MuJoCo Menagerie 原廠真實 3D 網格：同場比較 Universal Robots UR10e、KUKA LBR iiwa 14、Franka FR3 與 ABB IRB 1200 的工作空間包絡球、6/7-DOF 與載重規格。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/industrial-arms.html) |
| [SO-101 × Go2 × MicroDuck × Allegro 機器人節拍派對](beat_party.md) | 四台原廠真實 3D 機器人同台霓虹派對！內建 Web Audio 合成節拍器與現場麥克風 FFT 音樂同步，跟隨 BPM 即時點頭、踏步、揮爪與 3D 頻譜柱共舞——演講開場神物。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/beat-party.html) |
| [XLeRobot 第一人稱雙手 SO-101 居家互動實驗室](xlerobot.md) | 以 XLeRobot 頭部攝影機第一人稱視角操作兩支原廠 SO-101 機械臂！支援 MediaPipe 雙手同時追蹤，挑戰開冰箱拿飲料、拉抽屜、擦桌面污漬、澆花、摘水果與雙手桌面電子鼓。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/xlerobot.html) |

[← 回到 Physical AI 互動實驗室總覽](README.md)
