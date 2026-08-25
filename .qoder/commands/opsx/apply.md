# /opsx:apply - 实现功能

## 概述

按照 tasks.md 中的任务清单，使用 TDD 方式逐步实现功能。

## 触发方式

```
/opsx:apply
```

## 关联技能

- `executing-plans` - 按计划执行
- `test-driven-development` - RED-GREEN-REFACTOR 循环

## 工作流程

### 1. 加载上下文

读取当前变更的文档：
- `proposal.md` - 理解目标
- `specs/` - 理解需求
- `design.md` - 理解技术方案
- `tasks.md` - 获取任务清单

### 2. 选择下一个任务

从未完成的任务中选择下一个（按顺序）。

### 3. TDD 循环

对每个任务执行 RED-GREEN-REFACTOR：

```
RED     → 写失败的测试
GREEN   → 写最少的代码让测试通过
REFACTOR → 在测试通过的情况下优化
```

### 4. 验证并标记

- 运行所有测试，确认通过
- 在 tasks.md 中标记任务完成 `[x]`
- 提交代码

### 5. 重复

重复步骤 2-4，直到所有任务完成。

### 6. 完成检查

所有任务完成后：
- 运行完整测试套件
- 自我审查代码质量
- 验证所有需求已满足
- 准备归档

## 注意事项

- 每个任务验证后再进入下一个
- 遇到问题时使用 `systematic-debugging` 技能
- 不要跳过测试
- 不要提前实现不需要的功能

## 下一步

实现完成后，使用 `/opsx:archive` 归档变更。
