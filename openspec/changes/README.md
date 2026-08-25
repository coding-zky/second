# 活跃变更（Changes）

此目录追踪所有进行中的变更。

## 目录结构

每个变更包含以下文件：

```
changes/<变更名>/
├── proposal.md    # 为什么要做，做什么
├── specs/         # 增量规范（Delta Specs）
│   └── <领域>/
│       └── spec.md
├── design.md      # 技术方案
└── tasks.md       # 实现清单
```

## 工作流

1. 创建变更目录
2. 编写 proposal.md（动机和范围）
3. 编写 specs/（Delta Spec 格式）
4. 编写 design.md（技术方案）
5. 编写 tasks.md（实现清单）
6. 人工审查确认
7. 按 tasks.md 逐步实现（TDD）
8. 完成后归档到 `archive/`

## 示例

参考 `example-change/` 目录了解完整的变更结构。
