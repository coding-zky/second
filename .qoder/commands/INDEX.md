# OpenSpec 命令索引

## 可用命令

当用户输入以下命令时，请读取对应的文档并按照工作流程执行：

### 核心工作流

- `/opsx:explore` - 探索需求
  - 文档：[explore.md](./opsx/explore.md)
  - 技能：brainstorming
  - 用途：理清需求，探索替代方案

- `/opsx:propose <变更名>` - 提出变更
  - 文档：[propose.md](./opsx/propose.md)
  - 技能：writing-plans
  - 用途：创建完整的变更提案

- `/opsx:apply` - 实现功能
  - 文档：[apply.md](./opsx/apply.md)
  - 技能：executing-plans, test-driven-development
  - 用途：按任务清单逐步实现

- `/opsx:archive` - 归档变更
  - 文档：[archive.md](./opsx/archive.md)
  - 技能：verification-before-completion
  - 用途：归档已完成的变更

### 技能命令

- `/skills:brainstorming` - 头脑风暴
  - 文档：[brainstorming](../skills/brainstorming/SKILL.md)

- `/skills:writing-plans` - 编写计划
  - 文档：[writing-plans](../skills/writing-plans/SKILL.md)

- `/skills:executing-plans` - 执行计划
  - 文档：[executing-plans](../skills/executing-plans/SKILL.md)

- `/skills:test-driven-development` - 测试驱动开发
  - 文档：[test-driven-development](../skills/test-driven-development/SKILL.md)

- `/skills:systematic-debugging` - 系统化调试
  - 文档：[systematic-debugging](../skills/systematic-debugging/SKILL.md)

- `/skills:verification-before-completion` - 完成前验证
  - 文档：[verification-before-completion](../skills/verification-before-completion/SKILL.md)

- `/skills:requesting-code-review` - 请求代码审查
  - 文档：[requesting-code-review](../skills/requesting-code-review/SKILL.md)

## 使用说明

当用户输入 `/opsx:xxx` 或 `/skills:xxx` 时：

1. 读取对应的文档文件
2. 理解工作流程和要求
3. 按照文档中的步骤执行
4. 调用相关的技能

## 命令优先级

1. 流程命令（/opsx:*）优先
2. 技能命令（/skills:*）次之
