# 需求规格：用户认证模块

## 功能需求

### FR-1 用户注册

- 用户提供邮箱和密码完成注册
- 邮箱格式校验（RFC 5322）
- 密码强度要求：最少 8 位，包含字母和数字
- 邮箱不可重复注册
- 注册成功后返回 JWT Token
- 密码使用 BCrypt 哈希存储（cost factor = 12）

### FR-2 用户登录

- 用户提供邮箱和密码完成登录
- 登录成功后返回 JWT Token（access token + refresh token）
- Access Token 有效期 24 小时
- Refresh Token 有效期 7 天
- 登录失败不暴露具体原因（统一返回"邮箱或密码错误"）

### FR-3 Token 刷新

- 使用有效的 Refresh Token 获取新的 Access Token
- Refresh Token 使用后失效（一次性）
- 无效的 Refresh Token 返回 401

### FR-4 用户登出

- 登出后将 Refresh Token 加入黑名单
- 登出后该 Refresh Token 不可再使用

### FR-5 受保护路由

- 未携带 Token 的请求返回 401
- Token 过期返回 401
- Token 格式错误返回 401
- 有效 Token 的请求正常放行，并将用户信息注入请求上下文

## 非功能需求

### NFR-1 安全

- 密码使用 BCrypt 哈希，cost factor ≥ 12
- JWT 使用 HS256 签名（MVP 阶段），密钥通过环境变量配置
- 所有认证相关端点启用 HTTPS（生产环境）
- 登录接口限流：同一 IP 每分钟最多 10 次请求

### NFR-2 性能

- 登录接口响应时间 < 500ms（P95）
- Token 验证响应时间 < 50ms（P95）

### NFR-3 可测试性

- 后端单元测试覆盖率 > 80%
- 所有 API 端点有集成测试
- 前端组件有单元测试

## 数据模型

### User 表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | Long | PK, Auto | 主键 |
| email | String(255) | Unique, Not Null | 邮箱 |
| password | String(255) | Not Null | BCrypt 哈希密码 |
| createdAt | LocalDateTime | Not Null | 创建时间 |
| updatedAt | LocalDateTime | Not Null | 更新时间 |

### TokenBlacklist 表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | Long | PK, Auto | 主键 |
| token | String(512) | Unique, Not Null | 黑名单 Token |
| expiresAt | LocalDateTime | Not Null | Token 过期时间 |

## API 契约

### POST /api/auth/register

**请求体：**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123"
}
```

**成功响应（201）：**
```json
{
  "accessToken": "eyJ...",
  "refreshToken": "eyJ...",
  "user": { "id": 1, "email": "user@example.com" }
}
```

**错误响应：**
- 400：邮箱格式错误或密码强度不足
- 409：邮箱已注册

### POST /api/auth/login

**请求体：**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123"
}
```

**成功响应（200）：**
```json
{
  "accessToken": "eyJ...",
  "refreshToken": "eyJ...",
  "user": { "id": 1, "email": "user@example.com" }
}
```

**错误响应：**
- 401：邮箱或密码错误

### POST /api/auth/refresh

**请求体：**
```json
{
  "refreshToken": "eyJ..."
}
```

**成功响应（200）：**
```json
{
  "accessToken": "eyJ...",
  "refreshToken": "eyJ..."
}
```

**错误响应：**
- 401：Refresh Token 无效或已过期

### POST /api/auth/logout

**请求体：**
```json
{
  "refreshToken": "eyJ..."
}
```

**成功响应（200）：**
```json
{
  "message": "登出成功"
}
```

### GET /api/auth/me

**请求头：**
```
Authorization: Bearer <accessToken>
```

**成功响应（200）：**
```json
{
  "id": 1,
  "email": "user@example.com",
  "createdAt": "2026-08-25T10:00:00Z"
}
```

**错误响应：**
- 401：未认证
