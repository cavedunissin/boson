# MuJoCo 智慧工廠分揀工作站：UR5e × Robotiq 2F-85 物理驗收實驗室

> **領域分類**：MuJoCo 物理驗收與 Skill 對照 ｜ **技術標籤**：`UR5e + 2F-85` `P0/P1 Gates` `MuJoCo Skill A/B`

以 **UR5e 六軸機械臂 + Robotiq 2F-85 雙指夾爪** 三色工件（紅、藍、黃）輸送帶分揀工作站為案例，呈現獨立物理驗收器（Independent Evaluator）的 **P0-01～P0-11 硬性物理門檻**：包含停帶漂移 `< 10 mm / 0.5 s`、雙指實接觸夾持並抬升 `≥ 75 mm` 維持 `≥ 120 ms`、正確料盒八角點與穩定 `≥ 300 ms`、最終 `XY ≤ 10 mm`、最大穿透 `≤ 2.0 mm`，以及錯放料盒／未抬高／搬運掉落／頂視相機斷訊／強制超時等負例防假通關檢查。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/mujoco-workcell.html?embed=1" %}
CAVEDU Physical AI Playground — MuJoCo 智慧工廠分揀工作站（UR5e × Robotiq 2F-85）
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/mujoco-workcell.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/mujoco-workcell.html)

## 引用出處與上游版本聲明

本實驗依據 **CAVEDU Physical AI Playground × MuJoCo Skill AGY 開工包 v1.0（2026-12-30）** 規格建置，引用下列開源專案與原廠技術文件：

- **[coolbeevip/mujoco-skills](https://github.com/coolbeevip/mujoco-skills/tree/ee3d0c04a12c031094be4e07908ab8a18b0831f1)**（commit `ee3d0c04a12c031094be4e07908ab8a18b0831f1`，MIT License）— B 組 MuJoCo Skill 驗證與重播方法論參考
- **[coolbeevip/mujoco-industrial-workcell](https://github.com/coolbeevip/mujoco-industrial-workcell/tree/6d9280b16f36490421d4d5bf0de622390548151d)**（commit `6d9280b16f36490421d4d5bf0de622390548151d`）— 智慧工廠工作站 Gallery 參考案例
- **[google-deepmind/mujoco_menagerie](https://github.com/google-deepmind/mujoco_menagerie/tree/0b8773ab17a2472e819ac366cd9f73d4df352435)**（commit `0b8773ab17a2472e819ac366cd9f73d4df352435`）— 原廠 UR5e (`universal_robots_ur5e/ur5e.xml`) 與 Robotiq 2F-85 (`robotiq_2f85/2f85.xml`) MJCF 模型來源
- **[Google DeepMind MuJoCo 4.0.0](https://mujoco.readthedocs.io/en/stable/modeling.html)**（Apache-2.0）— 原廠物理模擬與 Python API 規格
- **[coolbeevip/microduck-garden-house](https://github.com/coolbeevip/microduck-garden-house/tree/21c41295fc24aa7c715918ac9d7020568a2243ff)**（commit `21c41295fc24aa7c715918ac9d7020568a2243ff`）— 後續移植研究參考

> **誠實邊界聲明**：本網頁為瀏覽器端 Canvas 2D 教學原型與驗收邏輯視覺化，並非本機原生 Python MuJoCo 4.0.0 求解器；完整原生 MJCF 物理實測與 A/B 基準請於本機獨立虛擬環境執行 `mujoco==4.0.0`。

## 延伸閱讀：我還可以做什麼

- [AI 智慧工廠](factory.md)
- [SO-101 MuJoCo WASM 機械手臂實驗室](so101.md)
- [NVIDIA 5-Step SimReady 資產自動化管線](simready_pipeline.md)
- [🛒 SO-ARM101 AI 機械手臂實驗 PRO 套件（RobotKingdom） ↗](https://robotkingdom.com.tw/product/woworobo-so-arm101-ai-arm-kit-pro-3d-assembly/)
