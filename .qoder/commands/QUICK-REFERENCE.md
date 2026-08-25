# 命令快速参考

## OpenSpec 工作流

```
explore → propose → apply → archive
 探索      提案      实现     归档
```

## 命令速查

| 命令 | 用途 | 关联技能 |
|------|------|----------|
| `/opsx:explore` | 探索需求，理清思路 | brainstorming |
| `/opsx:propose <名称>` | 创建变更提案 | writing-plans |
| `/opsx:apply` | 按任务清单实现 | executing-plans, TDD |
| `/opsx:archive` | 归档已完成变更 | verification |

## 技能速查

| 技能 | 使用时机 |
|------|----------|
| brainstorming | 实现之前 |
| writing-plans | 设计之后 |
| executing-plans | 实现中 |
| TDD | 每个功能 |
| systematic-debugging | 遇到 Bug |
| verification | 完成之前 |
| code-review | 审查之前 |

## 变更目录结构

```
openspec/changes/<名称>/
├── proposal.md    # 动机和范围
├── specs/         # Delta Specs
├── design.md      # 技术方案
└── tasks.md       # 实现清单
```
