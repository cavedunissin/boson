# Heuristic Learning × Physical AI｜實證工廠實驗室

> **領域分類**：MuJoCo 實證配對與論文 ｜ **技術標籤**：`arXiv:2612.48653` `MuJoCo 4.0` `10-Seed A/B`

依據南京大學最新論文 **[Heuristic Learning (arXiv:2612.48653)](https://arxiv.org/abs/2612.48653)** 與 MIT 原版 Skill（[giogio444/heuristic-learning](https://github.com/giogio444/heuristic-learning)，commit `07aae51f`），在原生 **MuJoCo 4.0.0 UR5e + Robotiq 2F-85 智慧工廠工作站**（[coolbeevip/mujoco-industrial-workcell](https://github.com/coolbeevip/mujoco-industrial-workcell)，commit `851fbc3d`）執行 **10-Seed 配對實測**（`201–331`，每組 3 件工件，A/B 交替執行順序，**20/20 Replay Verified, max state error = 0.0**）。

## 即時互動實驗（GitBook 內嵌）

{% embed url="https://cavedunissin.github.io/cavedu-physical-ai-playground/labs/heuristic-learning/index.html?embed=1" %}
CAVEDU Physical AI Playground — Heuristic Learning × Physical AI 實證工廠實驗室
{% endembed %}

- **全螢幕開啟**：[https://cavedunissin.github.io/cavedu-physical-ai-playground/labs/heuristic-learning/index.html](https://cavedunissin.github.io/cavedu-physical-ai-playground/labs/heuristic-learning/index.html)

## 核心實測結果（10 Episodes / 組）

| 指標 | A 固定等待 (9 ticks) | B 觀測式等待 |
|---|---:|---:|
| 完整任務／工件放置 | 10/10 · 30/30 | 10/10 · 30/30 |
| 每件模擬週期 | 12.1767 s | **11.4187 s（-6.23%）** |
| 平均 XY 放置誤差 | 1.860 mm | 1.824 mm |
| 非預期碰撞／掉落 | 0 / 0 | 0 / 0 |
| 模擬吞吐量（非產線實際產能） | 295.65 件/h | **315.27 件/h（+6.64%）** |

- **負例驗證（相機黑屏 `A-401 / B-401`）**：兩組皆安全失敗、0 件通過。
- **恢復探針（85 mm 偏移 `A-402 / B-402`）**：兩組各經 1 次補救後均成功。
- **關鍵誠實限制**：本次 B 組每個等待實際皆為 3 ticks，尚不能證明「感測自適應」優於「固定 3 ticks」，下一輪需補 `C = 固定 3 ticks` 消融實驗與凍結擾動。

## 延伸閱讀與相關論文

- [Heuristic Learning 論文（arXiv:2612.48653）](https://arxiv.org/abs/2612.48653)
- [Heuristic Learning Skill 原庫（MIT）](https://github.com/giogio444/heuristic-learning)
- [MuJoCo 智慧工廠分揀工作站（UR5e × 2F-85）](mujoco_workcell.md)
- [Microduck｜從行走策略到 Sim-to-Real](microduck_sim2real.md)
