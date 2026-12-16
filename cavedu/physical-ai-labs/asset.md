# SimReady 資產工作室

> **領域分類**：資產與物理 ｜ **技術標籤**：`Three.js` `Rapier WASM` `GLB/STL`

匯入 3D 模型或以照片近似生成容器，配置質量、摩擦係數與碰撞體並測試剛體物理。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/worldforge/index.html?embed=1" %}
CAVEDU Physical AI Playground — SimReady 資產工作室
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/worldforge/index.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/worldforge/index.html)
- **精簡內嵌網址**：`https://cavedunissin.github.io/cavedu-physical-ai-playground/worldforge/index.html?embed=1`

## 核心技術與物理原理

展示 3D 模型成為 SimReady 資產的核心條件：正確的碰撞幾何體、質量慣性與摩擦係數設定，決定剛體互動的真實度。

- OpenUSD / glTF 資產管線
- 剛體動力學 (Rapier)
- 物理材質摩擦與恢復係數
- 碰撞體幾何近似

## 動手操作與課堂觀察題

1. 觀察與調整：**物件質量與碰撞體尺寸**，記錄參數變化前後的指標差異。
2. 觀察與調整：**不同材質的滑動距離**，記錄參數變化前後的指標差異。
3. 觀察與調整：**機器人推動物體時的碰撞反應**，記錄參數變化前後的指標差異。

## 代表論文與官方技術來源

### 代表論文（Key Papers）
- [Approximate Convex Decomposition for 3D Meshes with Collision-Aware Concavity and Tree Search (CoACD)](https://arxiv.org/abs/2205.02961) — *Wei et al. · ACM TOG / SIGGRAPH 2022*
- [Orbit: A Unified Simulation Framework for Interactive Robot Learning Environments](https://arxiv.org/abs/2301.04195) — *Mittal et al. · IEEE RA-L 2023*

### 延伸教材與官方文件
- CAVEDU 教學：[碰撞與摩擦力設定教學](https://blog.cavedu.com/2026/11/18/isaac-simready-physics-authoring/)
- 官方文件：[機器人剛體與碰撞設定](https://docs.isaacsim.omniverse.nvidia.com/6.0.1/robot_setup_tutorials/tutorial_intro_assemble_robot.html)
- [NVIDIA SimReady Assets Documentation](https://docs.omniverse.nvidia.com/simready/latest/index.html)
- [Rapier Physics Engine Docs](https://rapier.rs/docs/)
- [Three.js Documentation](https://threejs.org/docs/)
- [CAVEDU GitBook 完整教材庫](https://cavedu.gitbook.io/cavedu)
