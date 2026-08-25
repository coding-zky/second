# 代理配置

本目录用于存放 AI 代理的专属配置文件。

## 支持的代理

| 代理 | 配置文件位置 | 说明 |
|------|-------------|------|
| Claude Code | 项目根目录 `CLAUDE.md` | 主配置文件 |
| Cursor | 项目根目录 `.cursorrules` | 规则文件 |
| Codex | 项目根目录 `AGENTS.md` | 多代理配置 |
| GitHub Copilot | `.github/copilot-instructions.md` | 指令文件 |
| Qoder IDE | `.qoder/` 目录 | 技能 + 命令 + 规则 |

## 说明

所有代理共享相同的方法论（OpenSpec + Superpowers），但通过各自的配置文件适配不同的交互方式。

如需为特定代理创建专属配置，请在此目录下创建对应的文件。
