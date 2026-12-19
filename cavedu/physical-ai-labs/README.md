# 🚀 Physical AI 互動實驗室（50 Labs）

{% hint style="success" %}
**免安裝、打開瀏覽器就能動手做！** 本專區完整收錄 **50 個 CAVEDU Physical AI 互動實驗室**，涵蓋機器人控制、MediaPipe 手勢遙操作、流體熱傳 CFD、世界模型與平行強化學習。每一頁皆附有核心原理簡介、課堂觀察題、代表論文，並直接**內嵌對應的互動模擬器**。

- 🌐 [開啟全站 Playground 總覽頁 ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/)
{% endhint %}

## 四大主題分類

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody>
<tr><td><strong>🤖 機器人與控制（21 Labs）</strong></td><td>SO-101、XLeRobot 第一人稱雙臂、Pollen MicroDuck、Unitree Go2、Allegro 靈巧手、人形機器人與工業機械臂。</td><td><a href="robotics.md">robotics.md</a></td></tr>
<tr><td><strong>🌊 流體與熱傳 CFD（7 Labs）</strong></td><td>D2Q9 氣流模擬、廠房熱流數位孿生、空調配置、虛擬風洞、OpenFOAM、WebGPU 3D 熱傳與 Photo-to-CFD。</td><td><a href="cfd.md">cfd.md</a></td></tr>
<tr><td><strong>🧠 感知與學習（15 Labs）</strong></td><td>Gemini Robotics、V-JEPA 2 × NVIDIA Cosmos 世界模型、256 隻小鴨 GPU 平行 RL、VLA、Skild S1 與 LeIsaac。</td><td><a href="perception-rl.md">perception-rl.md</a></td></tr>
<tr><td><strong>🏭 模擬與多代理（5 Labs）</strong></td><td>文字生成模擬世界、NVIDIA 5-Step SimReady 資產管線、群體智慧避讓與 AI 智慧工廠。</td><td><a href="simulation.md">simulation.md</a></td></tr>
</tbody></table>

## 🤖 機器人與控制（21 Labs）

| 實驗名稱（內嵌模擬器） | 簡介 |
| --- | --- |
| [Interactive Lab #01：Physics & Collision](lab01.md) | 五種情境動手理解機器人物理與碰撞：Mesh 比較、自由落體、斜面摩擦、夾爪抓取、錯誤 Collider。方塊開 CCD、120 Hz 子步，低摩擦也不穿模。 |
| [機械手臂操作實驗](arm.md) | 點選工作空間內任意目標，即時求解平面雙連桿逆向運動學與肘部構型切換。 |
| [自主駕駛實驗](drive.md) | 模擬彎道車道追蹤、轉向增益調整與前方障礙物距離煞車控制。 |
| [人形機器人實驗](human.md) | 調整軀幹傾角、膝關節與手臂姿態，觀察加權重心投影與足部支撐裕度。 |
| [無人機飛行實驗](drone.md) | 調整比例與微分增益，觀察垂直飛行器的目標高度追蹤、超越量與穩定時間。 |
| [Sim2Real 挑戰](gap.md) | 對比同一組控制器在不同質量與空氣阻力擾動下的軌跡誤差與穩健性。 |
| [MediaPipe 手勢遙操作](hand.md) | 透過本機攝影機手部關鍵點追蹤控制平面機械臂與夾爪，支援軌跡錄製與重播。 |
| [SO-101 MuJoCo 動力學](so101.md) | 在瀏覽器載入原廠 MuJoCo WASM 與 SO-101 原始 MJCF 模型，支援六軸致動器與手勢映射。 |
| [Interactive Lab #02：Soft Body 草莓抓取](softgrasp.md) | 預設抓草莓：六種易損物體 × 五種夾爪近似配置，探索柔體變形、接觸負荷熱圖、力回授與安全夾力搜尋。 |
| [Pollen MicroDuck 原廠 3D 雙足模擬器](microduck.md) | 載入 Pollen Robotics 原廠 MicroDuck 3D 網格與運動學結構：WASD 行走轉向、天線與頭部表情、支撐多邊形與「推一下」抗干擾恢復。 |
| [Unitree Go2 原廠 3D 步態與抗推擠實驗室](quadruped.md) | 載入 MuJoCo Menagerie 原廠 Unitree Go2 3D 網格：切換 Trot / Walk / Bound 步態、斜坡與階梯越障、側向推擠恢復與即時四足接觸相位圖。 |
| [雙臂協作（Bi-SO-101 / ALOHA）物體交接](bimanual.md) | 左右雙臂對向協作工作台：自動編排 Pick → 空中交接 → Place 流程、3D 末端軌跡與即時雙臂安全間距（Clearance）監測。 |
| [3D 四軸無人機風場抗干擾與穿環競速](quadrotor.md) | 6-DOF 四軸無人機串級 PID 飛行模擬：3D 陣風側風粒子干擾、動態馬達推力向量與自動穿過 6 座競速門框軌跡追蹤。 |
| [Wonik Allegro 原廠 16-DOF 靈巧手＋手勢遙操作](dexhand.md) | 載入 MuJoCo Menagerie 原廠 Wonik Allegro Hand STL：MediaPipe 21 點即時手指重定向遙操作、自動三軸翻轉與 3D 庫侖摩擦錐視覺化。 |
| [UMI 手持夾爪資料蒐集與遙操作實驗室](umi.md) | Stanford UMI 手持夾爪 3D 實體還原（黃色 TPU 指墊＋復位彈簧＋3 張 ArUco）：即時 115° 廣角腕部魚眼視角、光學夾寬量測、手勢遙操作與示範資料集匯出。 |
| [世界級人形機器人展示館（Unitree G1 × Apollo × H1）](humanoid_arena.md) | 載入 MuJoCo Menagerie 原廠真實人形 3D 網格：單一舞台比較 Whole-Body MPC、Helix 雙系統 VLA（7Hz+200Hz）與端到端視覺神經網路控制架構。 |
| [工業與協作機械手臂 3D 工作室（UR10e / KUKA / FR3 / ABB）](industrial_arms.md) | 載入 MuJoCo Menagerie 原廠真實 3D 網格：同場比較 Universal Robots UR10e、KUKA LBR iiwa 14、Franka FR3 與 ABB IRB 1200 的工作空間包絡球、6/7-DOF 與載重規格。 |
| [SO-101 × Go2 × MicroDuck × Allegro 機器人節拍派對](beat_party.md) | 四台原廠真實 3D 機器人同台霓虹派對！內建 Web Audio 合成節拍器與現場麥克風 FFT 音樂同步，跟隨 BPM 即時點頭、踏步、揮爪與 3D 頻譜柱共舞——演講開場神物。 |
| [XLeRobot 第一人稱雙手 SO-101 居家互動實驗室](xlerobot.md) | 以 XLeRobot 頭部攝影機第一人稱視角操作兩支原廠 SO-101 機械臂！支援 MediaPipe 雙手同時追蹤，挑戰開冰箱拿飲料、拉抽屜、擦桌面污漬、澆花、摘水果與雙手桌面電子鼓。 |

## 🌊 流體與熱傳 CFD（7 Labs）

| 實驗名稱（內嵌模擬器） | 簡介 |
| --- | --- |
| [CFD 氣流模擬](air.md) | 以 D2Q9 格子波茲曼法求解二維流場，觀察流道導流板與設備周圍的流速分布。 |
| [廠房熱流數位孿生原型](thermal.md) | 結合流場與被動溫度純量傳輸，觀察發熱機櫃周圍的對流冷卻與熱點擴散。 |
| [空調配置比較](hvac.md) | 在相同初始條件下進行 600 步對照，比較左右送風配置、風口數與死角溫度。 |
| [虛擬風洞](wind.md) | 調整入口流速與運動黏度，即時觀察圓柱障礙物周圍的速度場與尾流渦街。 |
| [OpenFOAM 工程案例與 AI 工具鏈](engineering.md) | 即時計算雷諾數並產出 OpenFOAM 矩形流道案例腳本，銜接真實工程 CFD 與 PhysicsNeMo。 |
| [WebGPU 三維熱傳](thermal3d.md) | 利用 WebGPU Compute Shader 加速 64×40×24 三維對流擴散計算與互動高度切片檢視。 |
| [Photo-to-CFD 照片到虛擬風洞](photo.md) | 上傳照片擠出輪廓或匯入三維網格，投影至二維虛擬風洞並自動比較多角度尾流表現。 |

## 🧠 感知與學習（15 Labs）

| 實驗名稱（內嵌模擬器） | 簡介 |
| --- | --- |
| [SLAM 建圖探索](slam.md) | 操控機器人探索未知空間，以虛擬測距感測器即時建立二維佔據網格地圖。 |
| [機器人學習競技場](learn.md) | 在離散網格環境中訓練表格式 Q-learning 控制器，觀察探索率與策略收斂過程。 |
| [合成資料工廠](data.md) | 以隨機種子大量生成場景，一鍵匯出影像與標準二維邊界框（BBox）標註資料。 |
| [VLA 視覺語言動作實驗室](vla.md) | 六模式 VLA 教學沙盒：自然語言指令規劃、Action Chunk 視野、224×224 觀測與遠端 JSON 推論介面。 |
| [GelSight 視觸覺感測與防滑落實驗室](tactile.md) | 3D 彈性矽膠指尖壓觸四種表面紋理，即時合成 RGB 光度立體觸覺影像、滑動光流場與閉迴路自動補夾力防滑控制。 |
| [Gemini Robotics 具身推理 3D 展示廳](gemini.md) | DeepMind Gemini Robotics 風格展示廳：同一舞台切換 SO-101 / Unitree Go2 / Pollen MicroDuck，視覺化 3D 語意框、抓取 Affordance、軌跡點、安全護欄與可選即時 Gemini API。 |
| [Skild S1 風格：In-Context Learning 少樣本適應](incontext.md) | 免權重更新（Frozen Backbone）少樣本即時適應：將 1–3 組示範放進 Context Buffer，觀察原廠 SO-101 立即學會顏色反轉、高弧避障與堆疊新規則與 Cross-Attention 權重。 |
| [LeRobot EnvHub × NVIDIA LeIsaac 策略評估工作室](leisaac.md) | 搭載原廠 SO-101 3D STL 與 Front/Wrist 即時雙鏡頭：切換 3 種 LeIsaac 任務與 4 種策略（ACT / Diffusion / SmolVLA / GR00T N1.5），一鍵執行 10 回合基準評估與複製 lerobot-eval 指令。 |
| [World Models 工作室（Meta V-JEPA 2 × NVIDIA Cosmos）](world_models.md) | 同台對比兩大世界模型架構：開啟背景雜訊干擾比較 V-JEPA 2 潛在空間 CEM 能量收斂 vs 像素預測崩潰，並體驗 NVIDIA Cosmos 3 條平行宇宙未來預演與評分。 |
| [256 隻小鴨 GPU 平行強化學習視覺牆（Reward Hacking）](parallel_rl.md) | 單一畫布同時運行 256 隻平行訓練小鴨：觀察從 Gen 1 集體亂摔演化到 Gen 200 齊步衝刺，並即時調爆獎勵權重親眼目擊集體躺平省電、彈簧腿狂跳等 Reward Hacking 名場面。 |

## 🏭 模擬與多代理（5 Labs）

| 實驗名稱（內嵌模擬器） | 簡介 |
| --- | --- |
| [文字生成模擬世界](world.md) | 輸入中英文描述建立智慧倉庫，即時觀察多台自主移動機器人導航、LiDAR 掃描與動態避障。 |
| [SimReady 資產工作室](asset.md) | 匯入 3D 模型或以照片近似生成容器，配置質量、摩擦係數與碰撞體並測試剛體物理。 |
| [群體智慧](fleet.md) | 探索多台機器人在共享空間中的目標追蹤、局部避讓半徑與壅塞現象。 |
| [AI 智慧工廠](factory.md) | 以離散事件佇列模型比較輪詢與最短佇列派工策略在設備故障時的產能影響。 |
| [NVIDIA 5-Step SimReady 資產自動化管線](simready_pipeline.md) | 互動體驗 NVIDIA 5 步驟前沿 AI 資產自動化：生成網格 → 尺度對齊 → CoACD 凸包碰撞分解 → PBR 與物理參數 → 落體驗證並一鍵匯出 OpenUSD 與 MuJoCo XML。 |

