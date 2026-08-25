# 技术方案：用户认证模块

## 后端架构（Spring Boot 3 + Java 17）

### 分层设计

```
─────────────────────────────────────────────────┐
│  Controller 层（接收 HTTP 请求，参数校验）         │
│  AuthController                                   │
├─────────────────────────────────────────────────
│  Service 层（业务逻辑）                            │
│  AuthService                                      │
─────────────────────────────────────────────────┤
│  Repository 层（数据访问）                         │
│  UserRepository, TokenBlacklistRepository         │
├─────────────────────────────────────────────────┤
│  Model 层（数据模型）                              │
│  User, TokenBlacklist                             │
└─────────────────────────────────────────────────┘
```

### 关键组件

| 组件 | 类名 | 职责 |
|------|------|------|
| 控制器 | `AuthController` | 处理 /api/auth/* 请求 |
| 服务 | `AuthService` | 注册、登录、刷新、登出业务逻辑 |
| 安全配置 | `SecurityConfig` | Spring Security 配置，定义公开/受保护端点 |
| JWT 工具 | `JwtUtil` | Token 签发、验证、解析 |
| 过滤器 | `JwtAuthenticationFilter` | 请求拦截，Token 验证 |
| 异常处理 | `GlobalExceptionHandler` | 统一异常响应格式 |

### 依赖

```xml
<!-- pom.xml 关键依赖 -->
<dependency>spring-boot-starter-security</dependency>
<dependency>spring-boot-starter-data-jpa</dependency>
<dependency>spring-boot-starter-validation</dependency>
<dependency>jjwt-api, jjwt-impl, jjwt-jackson</dependency>
<dependency>postgresql</dependency>
<dependency>h2 (test)</dependency>
```

### JWT 配置

- 签名算法：HS256
- Access Token 有效期：24 小时
- Refresh Token 有效期：7 天
- 密钥：通过环境变量 `JWT_SECRET` 配置

## 前端架构（Next.js 14 + TypeScript）

### 页面结构

```
app/
├── (auth)/
│   ├── login/
│   │   └── page.tsx          # 登录页
│   ├── register/
│   │   ── page.tsx          # 注册页
│   └── layout.tsx            # 认证页面布局（居中卡片）
├── (dashboard)/
│   ├── layout.tsx            # 受保护布局（检查登录态）
│   └── page.tsx              # 首页（登录后可见）
```

### 关键组件

| 组件 | 路径 | 职责 |
|------|------|------|
| LoginForm | `src/components/auth/LoginForm.tsx` | 登录表单 |
| RegisterForm | `src/components/auth/RegisterForm.tsx` | 注册表单 |
| AuthProvider | `src/providers/AuthProvider.tsx` | 认证状态上下文 |
| useAuth Hook | `src/hooks/useAuth.ts` | 认证状态与操作 |

### 认证流程

```
登录 → 存储 Token (httpOnly cookie 或 localStorage)
     → AuthProvider 设置用户状态
     → 路由跳转到 dashboard

访问受保护页面 → layout.tsx 检查 Token
               → 无 Token 则跳转登录页
               → 有 Token 则正常渲染
```

### API 调用层

```typescript
// src/services/auth.ts
const authAPI = {
  register: (data) => POST /api/auth/register
  login: (data) => POST /api/auth/login
  refresh: (token) => POST /api/auth/refresh
  logout: (token) => POST /api/auth/logout
  getMe: () => GET /api/auth/me
}
```

## 安全设计

### 密码存储

- BCrypt 哈希，cost factor = 12
- 密码永不明文存储或传输（HTTPS）

### Token 安全

- Access Token 存储在内存（AuthProvider state）
- Refresh Token 存储在 httpOnly cookie（防止 XSS）
- Token 黑名单表防止已登出 Token 被重用

### CORS 配置

- 后端允许前端域名跨域
- 允许凭证（credentials: include）
