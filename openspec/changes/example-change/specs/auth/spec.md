# 认证模块规范（示例）

> 这是一个 Delta Spec 示例，展示增量规范的格式。

## ADDED Requirements

### Requirement: 用户注册

系统应允许用户通过邮箱和密码注册新账号。

#### 场景：正常注册

- **WHEN** 用户提交有效的邮箱和密码（至少 8 个字符）
- **THEN** 系统创建新用户，返回 JWT Token
- **AND** 密码使用 bcrypt 哈希存储

#### 场景：邮箱已存在

- **WHEN** 用户提交已注册的邮箱
- **THEN** 系统返回 HTTP 409，`{"error": "EMAIL_EXISTS"}`

#### 场景：密码过短

- **WHEN** 用户提交少于 8 个字符的密码
- **THEN** 系统返回 HTTP 400，`{"error": "PASSWORD_TOO_SHORT"}`

---

### Requirement: 用户登录

系统应允许已注册用户通过邮箱和密码登录。

#### 场景：正常登录

- **WHEN** 用户提交正确的邮箱和密码
- **THEN** 系统返回 JWT Token（有效期 24 小时）

#### 场景：密码错误

- **WHEN** 用户提交错误的密码
- **THEN** 系统返回 HTTP 401，`{"error": "INVALID_CREDENTIALS"}`

---

### Requirement: Token 验证

受保护的 API 端点应验证 JWT Token。

#### 场景：有效 Token

- **WHEN** 请求头包含有效的 `Authorization: Bearer <token>`
- **THEN** 请求正常处理

#### 场景：无效或过期 Token

- **WHEN** 请求头包含无效或过期的 Token
- **THEN** 系统返回 HTTP 401，`{"error": "TOKEN_INVALID"}`
