# CLAUDE.md - Claude Code Harness 配置

## 项目概述

这是一个基于 **Harness + OpenSpec + Superpowers** 方法论初始化的 AI Coding 项目。

## 核心原则

### 1. 规范驱动开发（OpenSpec）

**写代码之前，先写规范。**

- 所有需求文档化在 `openspec/specs/`
- 变更追踪在 `openspec/changes/`
- 每个变更包含：proposal.md、specs/、design.md、tasks.md

**工作流：**
1. `/opsx:explore` - 探索需求
2. `/opsx:propose <变更名>` - 创建提案
3. `/opsx:apply` - 实现任务
4. `/opsx:archive` - 归档已完成的变更

### 2. Superpowers 技能

**流程大于提示词** - 遵循方法论，而不仅仅是提示词。

**必选技能：**
- **brainstorming** - 任何实现之前
- **test-driven-development** - RED-GREEN-REFACTOR 循环
- **systematic-debugging** - 4 阶段根因分析
- **verification-before-completion** - 声称完成之前先证明可行

### 3. 测试驱动开发

**永远先写测试。**

- RED：写失败的测试
- GREEN：写最少的代码让测试通过
- REFACTOR：在测试通过的情况下优化

**没有例外，没有捷径。**

## 开发工作流

### 开始新功能

1. **头脑风暴** - 通过提问理解需求
2. **提案** - 在 `openspec/changes/<名称>/` 创建变更
3. **计划** - 在 `tasks.md` 中拆分任务
4. **实现** - 每个任务遵循 TDD
5. **审查** - 请求审查前先自我审查
6. **验证** - 证明一切正常
7. **归档** - 完成后移到归档

### 代码标准

- **语言**：JavaScript（ES modules）
- **Node 版本**：>= 20.0.0
- **测试**：Node.js 内置测试运行器
- **风格**：一致的命名、清晰的注释、DRY

### 文件组织

```
src/          - 源代码
test/         - 测试文件（镜像 src/ 结构）
openspec/     - 规范和变更
.qoder/       - AI 开发技能和命令
```

## 命令

```bash
npm run dev      # 启动开发服务器
npm test         # 运行测试
npm run lint     # 运行代码检查
```

## 重要提示

1. **绝不跳过测试** - 每个功能都需要测试
2. **绝不跳过验证** - 证明它可行
3. **遵循流程** - 技能是强制的，不是建议
4. **更新规范** - 保持规范与实现同步
5. **小步提交** - 逻辑性、增量变更

## 需要避免的反模式

- ❌ 不写测试就写代码
- ❌ 跳过头脑风暴
- ❌ 猜测而不是调试
- ❌ 不验证就声称"完成"
- ❌ 忽略规范

## 参考资源

- [OpenSpec 文档](https://github.com/Fission-AI/OpenSpec)
- [Superpowers 方法论](https://github.com/obra/superpowers)
- [技能库](./.qoder/skills/README.md)
