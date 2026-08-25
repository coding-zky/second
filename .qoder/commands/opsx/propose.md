# /opsx:propose - 提出变更

## 概述

创建完整的变更提案，包含动机、规范、设计和任务清单。

## 触发方式

```
/opsx:propose <变更名>
```

## 关联技能

- `writing-plans` - 拆分任务清单
- `brainstorming` - 理清设计思路

## 工作流程

### 1. 创建变更目录

```
openspec/changes/<变更名>/
├── proposal.md
├── specs/
├── design.md
└── tasks.md
```

### 2. 编写 proposal.md

包含以下内容：
- **动机**：为什么要做这个变更
- **范围**：包含和不包含什么
- **目标**：成功标准
- **非目标**：明确不做的事

### 3. 编写 specs/（Delta Spec）

使用增量规范格式：

```markdown
## ADDED Requirements    → 新增行为
## MODIFIED Requirements → 修改行为
## REMOVED Requirements  → 删除行为
```

每个 Requirement 包含 WHEN/THEN/AND 场景。

### 4. 编写 design.md

包含以下内容：
- 技术栈选择
- 架构设计
- API 设计
- 数据模型
- 安全考虑

### 5. 编写 tasks.md

将实现拆分为：
- 小的、可验证的任务
- 每个任务包含测试
- 按依赖关系排序
- 标注优先级

### 6. 等待审查

提案完成后，等待用户审查确认。

## 下一步

审查通过后，使用 `/opsx:apply` 开始实现。
