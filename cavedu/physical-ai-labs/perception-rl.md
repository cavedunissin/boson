# 🧠 感知與學習（10 Labs）

{% hint style="info" %}
Gemini Robotics、V-JEPA 2 × NVIDIA Cosmos 世界模型、256 隻小鴨 GPU 平行 RL、VLA、Skild S1 與 LeIsaac。 點選下方任一實驗即可在 GitBook 內直接操作 3D 模擬器。
{% endhint %}

| 實驗名稱 | 簡介 | 直接開啟 |
| --- | --- | --- |
| [SLAM 建圖探索](slam.md) | 操控機器人探索未知空間，以虛擬測距感測器即時建立二維佔據網格地圖。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=slam) |
| [機器人學習競技場](learn.md) | 在離散網格環境中訓練表格式 Q-learning 控制器，觀察探索率與策略收斂過程。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=learn) |
| [合成資料工廠](data.md) | 以隨機種子大量生成場景，一鍵匯出影像與標準二維邊界框（BBox）標註資料。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/lab.html?id=data) |
| [VLA 視覺語言動作實驗室](vla.md) | 六模式 VLA 教學沙盒：自然語言指令規劃、Action Chunk 視野、224×224 觀測與遠端 JSON 推論介面。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/vla.html) |
| [GelSight 視觸覺感測與防滑落實驗室](tactile.md) | 3D 彈性矽膠指尖壓觸四種表面紋理，即時合成 RGB 光度立體觸覺影像、滑動光流場與閉迴路自動補夾力防滑控制。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/tactile.html) |
| [Gemini Robotics 具身推理 3D 展示廳](gemini.md) | DeepMind Gemini Robotics 風格展示廳：同一舞台切換 SO-101 / Unitree Go2 / Pollen MicroDuck，視覺化 3D 語意框、抓取 Affordance、軌跡點、安全護欄與可選即時 Gemini API。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/gemini-robotics.html) |
| [Skild S1 風格：In-Context Learning 少樣本適應](incontext.md) | 免權重更新（Frozen Backbone）少樣本即時適應：將 1–3 組示範放進 Context Buffer，觀察官方 SO-101 立即學會顏色反轉、高弧避障與堆疊新規則與 Cross-Attention 權重。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/in-context.html) |
| [LeRobot EnvHub × NVIDIA LeIsaac 策略評估工作室](leisaac.md) | 搭載官方 SO-101 3D STL 與 Front/Wrist 即時雙鏡頭：切換 3 種 LeIsaac 任務與 4 種策略（ACT / Diffusion / SmolVLA / GR00T N1.5），一鍵執行 10 回合基準評估與複製 lerobot-eval 指令。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/leisaac-hub.html) |
| [World Models 工作室（Meta V-JEPA 2 × NVIDIA Cosmos）](world_models.md) | 同台對比兩大世界模型架構：開啟背景雜訊干擾比較 V-JEPA 2 潛在空間 CEM 能量收斂 vs 像素預測崩潰，並體驗 NVIDIA Cosmos 3 條平行宇宙未來預演與評分。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/world-models.html) |
| [256 隻小鴨 GPU 平行強化學習視覺牆（Reward Hacking）](parallel_rl.md) | 單一畫布同時運行 256 隻平行訓練小鴨：觀察從 Gen 1 集體亂摔演化到 Gen 200 齊步衝刺，並即時調爆獎勵權重親眼目擊集體躺平省電、彈簧腿狂跳等 Reward Hacking 名場面。 | [開啟 Lab ↗](https://cavedunissin.github.io/cavedu-physical-ai-playground/parallel-rl.html) |

[← 回到 Physical AI 互動實驗室總覽](README.md)
