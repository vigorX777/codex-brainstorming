# Codex Brainstorming 分析能力与 Visual Companion 升级设计

## 背景与动因

2026-07-30 初版 `codex-brainstorming` 解决了官方 Superpowers `brainstorming` 在 Codex 环境下的水土不服问题（去除了强制阻断门禁、窄化触发以避免打断日常修改、深度协同 Codex Plan Mode 与 Goal Mode）。

随后官方 Superpowers 发布了 v6.3.0，引入了更成熟的工程分析思想（Three Paths 任务分级、深入提炼与防膨胀解耦、多方案比选与 YAGNI、设计自检），并提供了基于 Node.js 的本地浏览器交互原型工具 Visual Companion（可视化伴侣）。

本次升级在**严格维持轻量化、窄触发、无强制阻断门禁**的原则下，将官方的优秀分析思维模型与 Visual Companion 完整吸收进 `codex-brainstorming`。

## 核心设计与权衡

### 1. 坚持不变的约束（非阻断与原生模式协同）
- **窄化触发**：仅限显式 `$codex-brainstorming` 或明确意图（“头脑风暴/梳理方案/比较思路/先讨论设计/发散或收敛方案”）。日常修复、已有计划、Goal Mode 自主推进中坚决不自动误触。
- **无强制阻断门禁**：官方 v6.3.0 规定无论 Spike/Bounded/Architectural 路径，未经用户在 Chat 显式输入 `yes` 批准，绝对禁止写代码；而 `codex-brainstorming` 坚持“分析归档工具而非人工审批门禁”的原则，方案收敛后直接沉淀设计并执行。
- **Codex 模式适配**：Plan Mode 期间不写文件，仅输出设计建议并参与最终计划；退出 Plan Mode 后先落 `docs/design/` 再执行；Goal Mode 期间平滑向目标推进。
- **高危操作针对性暂停**：对不可逆删除、资金、消息外发、权限变更与生产操作保持单点谨慎请示。

### 2. 吸收自官方 v6.3.0 的核心分析能力
- **任务分级思维（Task Scale Framing）**：
  - **Spike**：可行性或不确定性探针，以最低成本验证并出具结论，代码属 throwaway；
  - **Bounded**：已有系统局部修改，针对已有代码流进行紧凑方案设计，免去繁重 spec 文档；
  - **Architectural**：新子系统或重大架构调整，进行深入多方案探索、隔离性设计与正规设计文档归档。
- **深入澄清与需求解耦（Clarification & Decomposition）**：
  - 单次只问一个最有价值的问题，优先使用选项（Multiple Choice）加速收敛；
  - 遇到庞大多子系统时，主动协助拆分为子项目，避免单次设计过载。
- **多方案权衡与 YAGNI**：
  - 对非平凡问题列出 2-3 种不同权衡的备选方案，给出推荐理由，坚决剔除多余特性（Ruthless YAGNI）。
- **设计自检（Design Self-Review）**：
  - 落地设计记录时检查：无占位符（TBD/TODO）、前后逻辑自洽、范围聚焦、消除二义性。

### 3. 集成 Visual Companion（可视化伴侣）
- 将 `scripts/`（包含 `server.cjs`、`start-server.sh`、`stop-server.sh`、`frame-template.html`、`helper.js`）以及 `visual-companion.md` 纳入 Skill 包。
- 遵循 Just-in-Time 原则：仅在 UI 原型、页面布局、架构图等视觉表达显著优于文字时，以独立单条消息提议开启可视化伴侣。
- 支持浏览器端选项点击交互（`state/events`）与终端对话融合。
- 任务切回文字讨论时推屏 `waiting.html`，任务结束调用 `stop-server.sh`。

## 文件变更与交付清单

1. `codex-brainstorming/SKILL.md`：核心工作流升级。
2. `codex-brainstorming/visual-companion.md`：可视化伴侣使用指南。
3. `codex-brainstorming/scripts/`：可视化伴侣本地服务及脚本。
4. `README.md`：功能更新与安装指引说明。
5. `docs/design/2026-09-17-upgrade-analysis-and-visual-companion.md`：本设计文档。
