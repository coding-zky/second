# my-second-project

基于 **Harness + OpenSpec + Superpowers** 三大核心理念初始化的 AI Coding 开发项目模板。

## 核心理念

### 1. Harness（驾驭工具运行环境）

为多种 AI 编码工具创建统一的配置层，确保不同工具遵循相同的开发规范：

| AI 工具 | 配置文件 |
|---------|----------|
| Claude Code | `CLAUDE.md` |
| Cursor | `.cursorrules` |
| Codex | `AGENTS.md` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| Qoder IDE | `.qoder/` 目录 |

### 2. OpenSpec（规范驱动开发）

**写代码之前，先写规范。** 参考 [OpenSpec](https://github.com/Fission-AI/OpenSpec)。

```
openspec/
├── specs/              # 系统规范（真实来源）
├── changes/            # 进行中的变更
│   └── <变更名>/
│       ├── proposal.md # 为什么要做，做什么
│       ├── specs/      # 增量规范（Delta Specs）
│       ├── design.md   # 技术方案
│       └── tasks.md    # 实现清单
└── config.yaml         # OpenSpec 配置
```

**工作流：** `explore` → `propose` → `apply` → `archive`

### 3. Superpowers（超能力技能方法论）

**流程大于提示词。** 参考 [Superpowers](https://github.com/obra/superpowers)。

| 技能 | 使用时机 |
|------|----------|
| brainstorming | 任何实现之前，理清需求 |
| writing-plans | 设计批准后，拆分任务 |
| executing-plans | 实现过程中，按计划执行 |
| test-driven-development | 每个功能，RED-GREEN-REFACTOR |
| systematic-debugging | 遇到 Bug 时，4 阶段根因分析 |
| verification-before-completion | 声称完成之前，证明可行 |
| requesting-code-review | 请求审查之前，自我审查 |

技能文件位于 `.qoder/skills/<技能名>/SKILL.md`。

## 项目结构

```
my-second-project/
├── CLAUDE.md                    # Claude Code Harness 配置
├── AGENTS.md                    # Codex 多代理配置
├── .cursorrules                 # Cursor 规则配置
├── .github/
│   └── copilot-instructions.md  # GitHub Copilot 指令
├── .qoder/                      # Qoder IDE 配置
│   ├── agents/                  # 代理配置
│   ├── commands/                # 对话命令
│   │   ├── INDEX.md             # 命令索引
│   │   └── opsx/                # OpenSpec 命令
│   ├── rules/                   # 开发规则
│   └── skills/                  # 技能库（7 个核心技能）
├── openspec/                    # 规范驱动开发
│   ├── config.yaml              # OpenSpec 配置
│   ├── specs/                   # 系统规范
│   └── changes/                 # 活跃变更
├── src/                         # 源代码
├── test/                        # 测试文件（镜像 src/ 结构）
├── docs/                        # 项目文档
├── package.json                 # Node.js 配置
└── .gitignore
```

## 开发工作流

```
1. 探索需求     →  /opsx:explore     →  苏格拉底式对话
2. 创建提案     →  /opsx:propose     →  生成变更文档
3. 人工审查     →  确认方案可行
4. 实现功能     →  /opsx:apply       →  TDD 逐步实现
5. 自我审查     →  code-review 技能
6. 验证完成     →  verification 技能
7. 归档变更     →  /opsx:archive     →  合并规范
```

## 命令

```bash
npm run dev      # 启动开发服务器
npm test         # 运行测试
npm run lint     # 检查代码质量
```

## 快速开始

1. 克隆此模板项目
2. 修改 `package.json` 中的项目名称和描述
3. 修改 `openspec/config.yaml` 中的项目信息
4. 在对话中输入 `/opsx:explore` 开始探索需求

## 参考资源

- [OpenSpec 文档](https://github.com/Fission-AI/OpenSpec)
- [Superpowers 方法论](https://github.com/obra/superpowers)
