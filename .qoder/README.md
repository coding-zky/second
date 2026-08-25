# .qoder 配置目录

本目录是 Qoder IDE 的核心配置，包含命令、规则和技能三大模块。

## 目录结构

```
.qoder/
├── README.md          # 本文件
├── agents/            # 代理配置
├── commands/          # 对话命令
│   ├── INDEX.md       # 命令索引
│   └── opsx/          # OpenSpec 命令
├── rules/             # 开发规则
│   ├── methodology.md # 方法论
│   ├── code-quality.md # 代码质量
│   ├── testing.md     # 测试规范
│   └── git-workflow.md # Git 工作流
└── skills/            # 技能库（7 个核心技能）
    ├── brainstorming/
    ├── writing-plans/
    ├── executing-plans/
    ├── test-driven-development/
    ├── systematic-debugging/
    ├── verification-before-completion/
    └── requesting-code-review/
```

## 快速开始

1. 阅读 [命令索引](./commands/INDEX.md) 了解可用命令
2. 阅读 [规则目录](./rules/README.md) 了解开发规范
3. 阅读 [技能库](./skills/README.md) 了解核心技能
