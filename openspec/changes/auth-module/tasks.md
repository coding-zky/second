# 任务清单：用户认证模块

## 任务列表

### 阶段 1：后端基础设施

- [x] 1.1 初始化 Spring Boot 项目骨架（pom.xml、Application 类、application.yml）
- [x] 1.2 创建 User 实体类和 UserRepository
- [x] 1.3 创建 TokenBlacklist 实体类和 Repository
- [x] 1.4 创建 JwtUtil 工具类（Token 签发/验证/解析）
- [x] 1.5 编写 1.2-1.4 的单元测试

### 阶段 2：后端安全配置

- [x] 2.1 创建 SecurityConfig（Spring Security 配置）
- [x] 2.2 创建 JwtAuthenticationFilter（JWT 请求过滤器）
- [x] 2.3 创建 GlobalExceptionHandler（统一异常处理）
- [x] 2.4 编写安全配置和过滤器的测试

### 阶段 3：后端 API 实现

- [x] 3.1 创建 AuthService（注册、登录、刷新、登出业务逻辑）
- [x] 3.2 创建 AuthController（REST 端点）
- [x] 3.3 创建 DTO 类（RegisterRequest, LoginRequest, AuthResponse 等）
- [x] 3.4 编写 API 集成测试

### 阶段 4：前端基础设施

- [x] 4.1 初始化 Next.js 项目骨架（package.json、tsconfig、tailwind.config）
- [x] 4.2 创建 AuthProvider 和 useAuth Hook
- [x] 4.3 创建 auth API 服务层（src/services/auth.ts）
- [x] 4.4 编写 AuthProvider 和 useAuth 的单元测试

### 阶段 5：前端页面实现

- [x] 5.1 创建登录页面（app/(auth)/login/page.tsx）+ LoginForm 组件
- [x] 5.2 创建注册页面（app/(auth)/register/page.tsx）+ RegisterForm 组件
- [x] 5.3 创建受保护布局（app/(dashboard)/layout.tsx）
- [x] 5.4 编写登录/注册组件的单元测试

### 阶段 6：联调与验证

- [x] 6.1 配置前端 API 基础 URL 和 CORS
- [x] 6.2 端到端测试：注册 → 登录 → 访问受保护页面 → 登出
- [x] 6.3 验证所有测试通过

## 进度

- 总任务数：20
- 已完成：20
- 进行中：0
