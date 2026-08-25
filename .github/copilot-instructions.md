# GitHub Copilot 指令

## 项目上下文

本项目使用 **Harness + OpenSpec + Superpowers** 方法论进行 AI 辅助开发。

## 核心指令

### 1. 规范驱动开发

**编码前，先检查规范：**

- 系统需求：`openspec/specs/`
- 活跃变更：`openspec/changes/`
- 每个变更包含：
  - `proposal.md` - 为什么要做
  - `specs/` - 需求和场景
  - `design.md` - 技术方案
  - `tasks.md` - 实现清单

**实现功能前：**
1. 阅读 `openspec/specs/` 中的相关规范
2. 检查 `openspec/changes/` 中是否有活跃变更
3. 遵循设计文档
4. 按照 tasks.md 实现

### 2. 测试驱动开发（必选）

**永远先写测试，没有例外。**

**RED-GREEN-REFACTOR 循环：**

1. **RED** - 写失败的测试
2. **GREEN** - 写最少的代码让测试通过
3. **REFACTOR** - 在测试通过的情况下优化

**测试要求：**
- 正常流程已测试
- 边界条件已测试
- 错误处理已测试
- 覆盖率 > 80%

### 3. Superpowers 技能

**流程大于提示词 - 遵循方法论：**

**实现前：**
- 使用头脑风暴方式理清需求
- 拆分为小的、可验证的任务

**实现中：**
- 严格遵循 TDD（RED-GREEN-REFACTOR）
- 按 tasks.md 中的顺序执行任务

**完成前：**
- 运行所有测试
- 自我审查代码质量
- 验证所有需求已满足

**调试时：**
- 观察 → 假设 → 验证 → 修复

### 4. 代码质量标准

**命名规范：**
- 函数：`camelCase`，描述性动词
- 变量：`camelCase`，有意义的名称
- 常量：`UPPER_SNAKE_CASE`
- 文件：`kebab-case`

**代码结构：**
- 小而专注的函数（单一职责）
- DRY（不要重复自己）
- YAGNI（你不会需要它）

### 5. Git 工作流

**提交信息格式：**
```
type(scope): description
```

**提交策略：**
- 小的、逻辑性的提交
- 测试和功能在同一个提交
- 清晰、描述性的信息

## 需要避免的反模式

- ❌ 不写测试就写代码
- ❌ 跳过计划/头脑风暴
- ❌ 猜测而不是系统地调试
- ❌ 不验证就声称"完成"
- ❌ 忽略规范

## 参考资源

- [OpenSpec](https://github.com/Fission-AI/OpenSpec)
- [Superpowers](https://github.com/obra/superpowers)
