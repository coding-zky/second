# Git 工作流规则

## 提交信息格式

```
type(scope): description

feat(auth): add user registration endpoint
fix(login): handle expired tokens correctly
docs(readme): update installation instructions
test(auth): add tests for password validation
refactor(utils): extract common validation logic
```

### 类型

| 类型 | 描述 |
|------|------|
| `feat` | 新功能 |
| `fix` | 修复 Bug |
| `docs` | 文档变更 |
| `test` | 添加/修改测试 |
| `refactor` | 重构（不改变行为） |
| `chore` | 构建/工具变更 |

## 提交策略

### MUST

- 小的、逻辑性的提交
- 一个功能一个提交
- 测试和实现可以在同一个提交
- 提交信息清晰、描述性

### SHOULD

- 每个提交可以独立运行
- 避免混合不相关的变更
- 提交前运行测试

## 分支策略（可选）

```
main            # 生产就绪
├── develop     # 开发分支
│   ├── feat/xxx    # 功能分支
│   ├── fix/xxx     # 修复分支
│   └── refactor/xxx # 重构分支
```

## 反模式

- ❌ 大型、不聚焦的提交
- ❌ 模糊的提交信息（如 "update"、"fix"）
- ❌ 混合不相关的变更
- ❌ 提交损坏的代码
