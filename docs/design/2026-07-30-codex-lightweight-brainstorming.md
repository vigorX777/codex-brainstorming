# Codex 轻量 Brainstorming Skill 设计

## 背景与目标

原 Codex 专属 `brainstorming` 会对非简单创作、功能设计和行为变更进行宽泛触发，并固定要求两次人工确认。这会把 Goal Mode 的自动续跑转化为重复等待确认，也会与 Codex Plan Mode 生成的实施计划形成重复流程。

本次将它拆成独立、公开维护的 Codex Skill，只保留需求澄清、方案比较、设计收敛和设计存档能力。

## 已确认约束

- 调用名为 `$codex-brainstorming`，与仓库、Skill 目录和受管注册名保持一致。
- 支持显式调用及少量明确的头脑风暴关键词，不再覆盖所有功能建设和行为修改。
- 不设置固定的设计确认或执行确认。
- Codex Plan Mode 是实施计划的唯一主导者；Skill 不生成第二套实施计划。
- Plan Mode 中不写文件。退出 Plan Mode 并开始实施后，先保存设计文档，再直接执行。
- 普通模式下若使用 Skill 完成建设任务，Skill 保存设计和必要的实施计划后直接执行。
- Goal Mode 不得因为 Skill 自身流程停在人工确认点。
- 不可恢复删除、发布或推送、发送消息、花费资金、权限变更和生产操作仍需针对性确认，除非用户已经明确授权。

## 方案选择

采用“设计与实施计划分离”的单一职责模型：

- `codex-brainstorming` 负责理解意图、检查隐含假设、比较方案、明确范围和验收标准，并保存设计记录。
- Plan Mode 负责调查、问答和最终 `<proposed_plan>`；该计划只保留在 Codex 任务记录中。
- 开始实施后，不重新设计、不复制 Plan Mode 计划，也不再次要求确认。

隐式触发保持开启，但通过窄化 `SKILL.md` 的 description 限定为“头脑风暴、梳理方案、比较思路、先讨论设计、发散或收敛方案”等明确意图。

## 范围与非目标

本次包含：

- 新建独立 Git 仓库和标准 Skill 元数据。
- 重写触发描述、模式路由、设计存档和确认边界。
- 通过 Skill Control Panel 将 Codex 路由切换到新实例。
- 建立公开 GitHub 仓库并推送首版。

本次不包含：

- 修改 Claude、Antigravity 或原版 Superpowers。
- 创建 GitHub Release 或版本标签。
- 为 Skill 增加脚本、模板、图标或外部工具依赖。
- 修改 Skill Control Panel 的实现或公共入口。

## 结构与维护方式

公开仓库为 `vigorX777/codex-brainstorming`，本地 checkout 为 `/Users/vigor/Vibecoding/codex-brainstorming`。

```text
codex-brainstorming/
├── README.md
├── LICENSE
├── docs/design/
└── codex-brainstorming/
    ├── SKILL.md
    └── agents/openai.yaml
```

仓库 checkout 是维护真相源。Codex 使用 Skill Control Panel 管理的 Agent 私有安装副本；后续修改先在仓库提交并推送，再从 checkout 更新受管实例。

## 风险与验收标准

主要风险是 description 仍然过宽、旧实例残留导致重复触发，或治理切换误伤其他 Agent 路由。

验收要求：

- `$codex-brainstorming` 和限定关键词可触发，普通修复、直接实施和已有计划不会误触发。
- Plan Mode 下只形成一份实施计划；执行开始时只落设计文档。
- Goal Mode 不出现 Skill 制造的固定确认点。
- Codex 只有一个有效轻量 `codex-brainstorming` 实例，来源指向独立仓库。
- Claude、Antigravity、原版 Superpowers 和隐藏旧路由保持不变。
- GitHub 仓库公开可访问，`main` 已推送且本地工作树干净。
