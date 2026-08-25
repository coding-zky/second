# AGENTS.md - 多代理配置

## 概述

本项目通过 **Harness** 概念支持多个 AI 编码代理。所有代理遵循相同的方法论：**OpenSpec + Superpowers**。

## 支持的代理

| 代理 | 配置文件 | 命令格式 |
|------|----------|----------|
| Claude Code | `CLAUDE.md` | `/opsx:*` |
| Cursor | `.cursorrules` | 规则引用 |
| Codex | `AGENTS.md`（本文件） | `@opsx-*` |
| GitHub Copilot | `.github/copilot-instructions.md` | 指令引用 |
| Qoder IDE | `.qoder/` 目录 | `/opsx:*` |

## 通用方法论

### 1. 规范驱动（OpenSpec）

**编码前，先检查规范：**

```
openspec/
├── specs/          # 系统需求（真实来源）
└── changes/        # 活跃变更
    └── <变更名>/
        ├── proposal.md
        ├── specs/
        ├── design.md
        └── tasks.md
```

**工作流：** 探索 → 提案 → 计划 → 实现（TDD）→ 验证 → 归档

### 2. 测试驱动开发（Superpowers）

**RED-GREEN-REFACTOR 循环：**
1. 写失败的测试（RED）
2. 写最少的代码（GREEN）
3. 在测试通过的情况下重构（REFACTOR）

### 3. Superpowers 技能

**所有代理的必选技能：**

| 技能 | 使用时机 |
|------|----------|
| `brainstorming` | 任何实现之前 |
| `writing-plans` | 设计批准后 |
| `executing-plans` | 实现过程中 |
| `test-driven-development` | 每个功能 |
| `systematic-debugging` | 遇到 Bug 时 |
| `verification-before-completion` | 声称完成之前 |
| `requesting-code-review` | 请求审查之前 |

**技能位置**：`.qoder/skills/<技能名>/SKILL.md`

## 开发工作流

### 1. 开始新功能

```
1. 头脑风暴需求
2. 创建变更：openspec/changes/<名称>/
3. 编写 proposal.md、specs/、design.md、tasks.md
4. 人工审查确认后开始实现
```

### 2. 实现功能

```
对 tasks.md 中的每个任务：
  1. 写测试（RED）
  2. 运行测试 - 确认失败
  3. 写实现（GREEN）
  4. 运行测试 - 确认通过
  5. 如需要则重构
  6. 标记任务完成
  7. 提交
```

### 3. 完成功能

```
1. 运行所有测试
2. 自我审查（requesting-code-review 技能）
3. 验证完成（verification-before-completion 技能）
4. 更新规范
5. 归档变更
```

## 文件结构

```
my-second-project/
├── .qoder/               # Qoder Harness 配置
│   ├── agents/           # 代理配置
│   ├── commands/         # 命令配置
│   ├── rules/            # 规则配置
│   └── skills/           # Superpowers 技能
├── openspec/             # OpenSpec 结构
│   ├── specs/            # 系统需求
│   ├── changes/          # 活跃变更
│   └── config.yaml       # 配置
├── src/                  # 源代码
├── test/                 # 测试文件
├── CLAUDE.md             # Claude Code 配置
├── .cursorrules          # Cursor 配置
├── AGENTS.md             # 多代理配置（本文件）
└── .github/
    └── copilot-instructions.md  # Copilot 配置
```

## 命令

```bash
npm run dev      # 启动开发
npm test         # 运行测试
npm run lint     # 检查代码质量
```

## 参考资源

- [OpenSpec 文档](https://github.com/Fission-AI/OpenSpec)
- [Superpowers 方法论](https://github.com/obra/superpowers)
