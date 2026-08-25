# /opsx:archive - 归档变更

## 概述

归档已完成的变更，将 Delta Spec 合并到系统规范中。

## 触发方式

```
/opsx:archive
```

## 关联技能

- `verification-before-completion` - 完成前验证

## 工作流程

### 1. 验证完成

在归档前确认：
- [ ] 所有 tasks.md 中的任务已完成
- [ ] 所有测试通过
- [ ] 代码已审查
- [ ] 文档已更新

### 2. 合并规范

将 `changes/<变更名>/specs/` 中的 Delta Spec 合并到 `openspec/specs/` 的对应规范中。

**合并规则：**
- `ADDED Requirements` → 追加到规范
- `MODIFIED Requirements` → 替换现有规范
- `REMOVED Requirements` → 从规范中删除
- `RENAMED Requirements` → 重命名

### 3. 移动变更目录

将变更目录移动到归档：

```
openspec/changes/<变更名>/ → openspec/changes/archive/<变更名>/
```

### 4. 更新索引

更新相关的 README 或索引文件。

## 注意事项

- 归档前必须完成所有验证
- 确保规范与实现一致
- 保留完整的变更记录供后续参考
