# 技术方案：用户认证模块（示例）

> 这是一个示例设计文档，展示技术方案的标准结构。

## 技术栈

- **密码哈希**：bcrypt（cost factor = 12）
- **Token**：JWT（RS256 签名）
- **存储**：SQLite（开发）/ PostgreSQL（生产）

## 架构设计

```
┌──────────┐     ┌──────────────┐     ┌──────────┐
│  Client  │────▶│ Auth Service │────▶│ Database │
└──────────┘     └──────────────┘     └──────────┘
                        │
                        ▼
                  ┌──────────┐
                  │ JWT 签发  │
                  └──────────┘
```

## API 设计

| 端点 | 方法 | 描述 |
|------|------|------|
| `/api/auth/register` | POST | 用户注册 |
| `/api/auth/login` | POST | 用户登录 |
| `/api/auth/refresh` | POST | 刷新 Token |
| `/api/auth/logout` | POST | 用户登出 |

## 数据模型

```sql
CREATE TABLE users (
  id          INTEGER PRIMARY KEY,
  email       VARCHAR(255) UNIQUE NOT NULL,
  password    VARCHAR(255) NOT NULL,  -- bcrypt hash
  created_at  TIMESTAMP DEFAULT NOW(),
  updated_at  TIMESTAMP DEFAULT NOW()
);
```

## 安全考虑

- 密码使用 bcrypt 哈希，cost factor ≥ 12
- JWT 使用 RS256 非对称签名
- Token 有效期 24 小时
- 登录失败不暴露具体原因（邮箱不存在 vs 密码错误）
