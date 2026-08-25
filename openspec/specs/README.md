# 系统规范（Specs）

此目录包含系统的**真实来源**——所有已确认的系统规范。

## 目录结构

```
specs/
├── <领域名>/
│   └── spec.md          # 该领域的完整规范
└── README.md            # 本文件
```

## 规范来源

规范通过 OpenSpec 工作流产生：

1. 在 `changes/<变更名>/specs/` 中创建 Delta Spec
2. 变更归档后，Delta Spec 合并到此目录的对应规范中

## Delta Spec 格式

```markdown
## ADDED Requirements    → 新增行为
## MODIFIED Requirements → 修改行为（替换现有）
## REMOVED Requirements  → 删除行为
## RENAMED Requirements  → 重命名（FROM:/TO:）
```
