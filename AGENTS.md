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

## 子模块架构

本项目采用 **AIWorkSpace** 架构，通过 Git Submodule 将前端和后端拆分为独立仓库，统一管理。

### 子模块说明

| 子模块 | 路径 | 职责 |
|--------|------|------|
| `frontend` | `frontend/` | 前端应用：用户界面、交互逻辑、页面路由、状态管理、API 调用层 |
| `backend` | `backend/` | 后端服务：API 接口、业务逻辑、数据模型、数据库操作、认证鉴权 |

### 方法论约束

**重要：** `frontend` 和 `backend` 虽然是独立仓库，但作为本项目的子模块，**必须严格遵循项目核心的 OpenSpec + Superpowers 方法论**：

- **规范驱动**：任何功能开发前，必须在主项目的 `openspec/` 中创建对应的变更提案和规范
- **测试驱动开发**：每个子模块内部必须执行 RED-GREEN-REFACTOR 循环
- **Superpowers 技能**：所有必选技能（brainstorming、writing-plans、executing-plans 等）在子模块开发中同样适用

### Submodule Git 工作流规范

```
# 1. 在子模块内进行开发和提交
cd frontend/
# ... 修改代码 ...
git add -A && git commit -m "feat: 添加用户登录页面"

# 2. 回到主项目，更新 submodule 引用
cd ..
git add frontend
git commit -m "chore: 更新 frontend 子模块引用"

# 3. 克隆项目时，需递归拉取子模块
git clone --recurse-submodules <repo-url>

# 4. 已有克隆中拉取子模块更新
git submodule update --init --recursive
```

**关键规则：**
- 子模块内的修改必须在子模块内提交，不能直接在主项目中提交子模块的变更
- 子模块提交后，**必须**在主项目中更新 submodule 引用并一并提交
- 禁止在主项目中直接修改子模块的文件而不更新引用

## 技术选型约束

AI 代理在 `frontend/` 和 `backend/` 子模块中进行开发时，**必须使用以下技术栈**，不得自行引入其他框架或语言。

### 前端技术栈（`frontend/` 子模块）

| 层 | 选型 | 说明 |
|----|------|------|
| 框架 | **Next.js 14+（App Router）** | 文件即路由，`app/` 目录结构，Server/Client Components |
| 语言 | **TypeScript（严格模式）** | `strict: true`，禁止 `any` 类型 |
| 样式 | **Tailwind CSS** | 原子化 CSS，与 Next.js 深度集成 |
| 状态管理 | **Zustand** 或 React 内置（Context + useReducer） | 优先使用内置方案，复杂状态再引入 Zustand |
| 数据请求 | **TanStack Query（React Query）** | 服务端状态管理，缓存与同步 |
| 表单 | **React Hook Form + Zod** | 表单验证与类型安全 |
| 部署 | **Vercel** | 零配置部署，push 即上线 |

### 后端技术栈（`backend/` 子模块）

| 层 | 选型 | 说明 |
|----|------|------|
| 框架 | **Spring Boot 3** | 企业级后端框架，注解驱动 |
| 语言 | **Kotlin** | 语法简洁，与 TypeScript 风格接近，Spring Boot 3 官方一等支持 |
| ORM | **Spring Data JPA + Hibernate** | 数据访问层，Repository 模式 |
| 数据库 | **PostgreSQL** | 主数据库 |
| 认证 | **Spring Security + JWT** | 认证鉴权，OAuth2 支持 |
| API 文档 | **SpringDoc OpenAPI（Swagger）** | 自动生成 API 文档，便于前后端联调 |
| 构建 | **Gradle（Kotlin DSL）** | 构建工具，`build.gradle.kts` |
| 部署 | **Docker** | 容器化部署，配合 `docker-compose` 本地开发 |

### 前后端协同规范

- **API 契约**：后端通过 SpringDoc 自动生成 OpenAPI 规范，前端基于此生成 TypeScript 类型定义
- **数据格式**：统一使用 JSON，日期时间格式为 ISO 8601（`yyyy-MM-dd'T'HH:mm:ss.SSSZ`）
- **错误格式**：统一错误响应结构 `{ code, message, details }`
- **CORS**：后端配置允许前端域名的跨域请求

### 技术选型决策原则

AI 代理在开发过程中遇到技术选择时，遵循以下优先级：

1. **优先使用已选技术栈内的方案**，不得随意引入新的第三方库
2. 如需引入新依赖，必须在 `proposal.md` 中说明理由并获得人工确认
3. 优先使用框架内置功能，其次使用官方推荐的社区库
4. 禁止引入已停止维护或 Star 数低于 1k 的库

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
├── frontend/             # [Submodule] Next.js 前端应用
│   ├── app/              # Next.js App Router 页面
│   ├── src/              # 前端源代码（components, hooks, utils 等）
│   └── test/             # 前端测试文件
├── backend/              # [Submodule] Spring Boot 后端服务
│   ├── src/
│   │   ├── main/kotlin/  # Kotlin 源代码
│   │   └── test/kotlin/  # 后端测试文件
│   └── build.gradle.kts  # Gradle 构建配置
├── src/                  # 主项目公共源代码
├── test/                 # 主项目公共测试文件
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
