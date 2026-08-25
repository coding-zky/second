# 方法论规则

## 核心原则

### Process over Prompt（流程大于提示词）

给 AI 套上软件工程的纪律与护栏，让它像资深工程师一样工作：
- **先思考**，再动手
- **先测试**，再编码
- **先验证**，再完成

## 三大支柱

### 1. OpenSpec - 规范驱动

**核心理念**：在写代码之前，先就"要构建什么"达成一致。

**工作流**：
```
explore → propose → apply → archive
 探索      提案      实现     归档
```

**关键产物**：
- `proposal.md` - 为什么要做，做什么
- `specs/` - 需求和场景（Delta Specs）
- `design.md` - 技术方案
- `tasks.md` - 实现清单

#### Delta Spec 格式

```markdown
## ADDED Requirements    → 新增行为
## MODIFIED Requirements → 修改行为（替换现有）
## REMOVED Requirements  → 删除行为
## RENAMED Requirements  → 重命名（FROM:/TO:）
```

### 2. Superpowers - 技能驱动

**核心理念**：通过可组合的技能覆盖完整开发流程。

**核心技能链**：
```
brainstorming → writing-plans → executing-plans
     ↓               ↓               ↓
 理清需求        拆分任务        逐步实现
                                      ↓
              verification ← code-review
                  ↓
              完成验证
```

### 3. TDD - 测试驱动

**核心理念**：先写测试，永远如此。

**RED-GREEN-REFACTOR 循环**：
```
RED         →  GREEN       →  REFACTOR
写失败测试     写最少代码通过    重构优化
    ↑                              |
    └──────────────────────────────┘
              保持测试通过
```

## 完整开发流程

```
1. 探索阶段     →  /opsx:explore     →  brainstorming 技能
2. 提案阶段     →  /opsx:propose     →  writing-plans 技能
3. 审查阶段     →  人工审查
4. 实现阶段     →  /opsx:apply       →  executing-plans + TDD
5. 审查阶段     →  code-review 技能
6. 验证阶段     →  verification 技能
7. 归档阶段     →  /opsx:archive
```

## 规则层级

### MUST - 强制规则

- ✅ 先写规范，再写代码
- ✅ 先写测试，再写实现
- ✅ 使用系统化调试流程
- ✅ 完成前必须验证
- ✅ 遵循 RED-GREEN-REFACTOR 循环

### SHOULD - 推荐规则

- ✅ 小步提交
- ✅ 清晰的命名
- ✅ 完整的错误处理
- ✅ 及时的文档更新

### MAY - 可选规则

- ✅ 代码重构优化
- ✅ 性能优化
- ✅ 额外的测试覆盖

## 反模式清单

### 绝对禁止

- ❌ 不写规范直接编码
- ❌ 不写测试直接实现
- ❌ 猜测性问题而不是调试
- ❌ 声称"完成"但不验证
- ❌ 跳过 brainstorming
