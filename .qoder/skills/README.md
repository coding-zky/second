# 技能库（Superpowers）

本目录包含 AI 开发的核心技能，参考 [Superpowers](https://github.com/obra/superpowers) 方法论。

## 核心技能

| 技能 | 目录 | 使用时机 |
|------|------|----------|
| 头脑风暴 | `brainstorming/` | 任何实现之前 |
| 编写计划 | `writing-plans/` | 设计批准后 |
| 执行计划 | `executing-plans/` | 实现过程中 |
| 测试驱动开发 | `test-driven-development/` | 每个功能 |
| 系统化调试 | `systematic-debugging/` | 遇到 Bug 时 |
| 完成前验证 | `verification-before-completion/` | 声称完成之前 |
| 请求代码审查 | `requesting-code-review/` | 请求审查之前 |

## 技能链

```
brainstorming → writing-plans → executing-plans
     ↓               ↓               ↓
 理清需求        拆分任务        逐步实现
                                      ↓
              verification ← code-review
                  ↓
              完成验证
```

## 使用方式

- 根据上下文自动触发
- 或通过命令手动调用：`/skills:<技能名>`

## 技能优先级

1. **流程技能优先**：brainstorming、debugging
2. **然后是实现技能**：TDD、代码审查
