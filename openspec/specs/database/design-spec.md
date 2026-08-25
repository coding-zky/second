# 数据库设计规范

> 适用项目：AI 对话应用
> 技术栈：Spring Boot 3 + JPA + MySQL + Flyway
> 版本：v1.0 | 2026-08-25

---

## 1. 主键策略

### 1.1 三种方案对比

| 维度 | 自增 ID（AUTO_INCREMENT） | UUID | 雪花算法（Snowflake） |
|------|:---:|:---:|:---:|
| 长度 | 8 字节（BIGINT） | 16 字节（BINARY）/ 36 字符（VARCHAR） | 8 字节（BIGINT） |
| 生成方式 | 数据库自动生成 | 应用层生成 | 应用层生成 |
| 有序性 | 严格递增 | 无序 | 趋势递增 |
| 分布式友好 | 否（主从冲突风险） | 是 | 是 |
| 索引性能 | 最优（B+ 树顺序插入） | 差（随机写入导致页分裂） | 良（趋势递增减少页分裂） |
| 可读性 | 好（1, 2, 3...） | 差（550e8400-e29b-41d4...） | 中（1837492837461...） |
| 数据迁移 | 需重新映射 | 全局唯一，迁移友好 | 全局唯一，迁移友好 |

### 1.2 推荐方案：雪花算法（Snowflake）

**推荐理由：**

1. **AI 对话应用的写入特征**：对话消息是高频写入场景，单用户一次对话可能产生数十条消息。雪花算法的趋势递增特性既保证了索引性能，又避免了自增 ID 在分布式环境下的冲突问题。
2. **分布式部署可能性**：项目规划为长期迭代产品，未来可能拆分为微服务。雪花算法生成的 ID 全局唯一，跨库跨表不会冲突，为架构演进预留空间。
3. **数据迁移友好**：ID 在应用层生成，不依赖数据库自增序列，数据迁移、分库分表时无需重新映射。
4. **性能优于 UUID**：BIGINT 类型只有 8 字节，索引体积小、查询快，远优于 UUID 的 16 字节或 36 字符。

**不选自增 ID 的理由：** 虽然单体阶段自增 ID 最简单，但 AI 对话应用的消息表数据量增长快，未来分库分表时自增 ID 会产生全局冲突，迁移成本高。

**不选 UUID 的理由：** UUID 无序导致 B+ 树索引频繁页分裂，写入性能差；36 字符的字符串主键使二级索引体积膨胀 4 倍。

### 1.3 JPA Entity 标准写法

```java
@Entity
@Table(name = "conversations")
public class Conversation {

    @Id
    @Column(name = "id", nullable = false, updatable = false)
    private Long id;  // 由雪花算法在应用层生成，不使用 @GeneratedValue

    // ... 其他字段
}
```

**关键规则：**
- 主键字段类型为 `Long`（对应 MySQL `BIGINT UNSIGNED`）
- **不使用** `@GeneratedValue`，ID 由应用层雪花算法生成
- 字段标记 `updatable = false`，防止主键被意外修改

### 1.4 雪花算法实现建议

推荐使用成熟库 `hutool` 或 `mybatis-plus` 内置的雪花算法，避免自行实现：

```java
// 使用 hutool
import cn.hutool.core.lang.Snowflake;
import cn.hutool.core.util.IdUtil;

Snowflake snowflake = IdUtil.getSnowflake(workerId, datacenterId);
Long id = snowflake.nextId();
```

---

## 2. 公共字段规范

### 2.1 公共字段清单

每张业务表**必须**包含以下公共字段：

| 字段名 | 数据类型 | 允许 NULL | 默认值 | 说明 |
|--------|----------|:---------:|--------|------|
| `id` | BIGINT UNSIGNED | NOT NULL | — | 主键（雪花算法生成） |
| `created_time` | DATETIME(3) | NOT NULL | CURRENT_TIMESTAMP(3) | 创建时间，精确到毫秒 |
| `updated_time` | DATETIME(3) | NOT NULL | CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3) | 更新时间，精确到毫秒 |
| `creator_id` | BIGINT UNSIGNED | NULL | NULL | 创建人 ID，系统自动生成的数据可为空 |
| `updater_id` | BIGINT UNSIGNED | NULL | NULL | 更新人 ID |
| `is_deleted` | TINYINT(1) | NOT NULL | 0 | 逻辑删除标记：0=未删除，1=已删除 |

**字段设计理由：**

- `DATETIME(3)` 而非 `TIMESTAMP`：`DATETIME` 不受时区影响，`(3)` 保留毫秒精度，便于排查并发问题
- `creator_id` 允许 NULL：系统初始化数据、定时任务生成的数据没有明确的创建人
- `is_deleted` 使用 `TINYINT(1)` 而非 `BOOLEAN`：MySQL 原生不支持 BOOLEAN 类型，`TINYINT(1)` 是标准做法

### 2.2 JPA 基类（@MappedSuperclass + @EntityListeners）

```java
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseEntity {

    @Id
    @Column(name = "id", nullable = false, updatable = false)
    private Long id;

    @CreatedDate
    @Column(name = "created_time", nullable = false, updatable = false)
    private LocalDateTime createdTime;

    @LastModifiedDate
    @Column(name = "updated_time", nullable = false)
    private LocalDateTime updatedTime;

    @Column(name = "creator_id")
    private Long creatorId;

    @Column(name = "updater_id")
    private Long updaterId;

    @Column(name = "is_deleted", nullable = false)
    private Boolean isDeleted = false;

    // --- Getters and Setters ---

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public LocalDateTime getCreatedTime() { return createdTime; }
    public void setCreatedTime(LocalDateTime createdTime) { this.createdTime = createdTime; }

    public LocalDateTime getUpdatedTime() { return updatedTime; }
    public void setUpdatedTime(LocalDateTime updatedTime) { this.updatedTime = updatedTime; }

    public Long getCreatorId() { return creatorId; }
    public void setCreatorId(Long creatorId) { this.creatorId = creatorId; }

    public Long getUpdaterId() { return updaterId; }
    public void setUpdaterId(Long updaterId) { this.updaterId = updaterId; }

    public Boolean getIsDeleted() { return isDeleted; }
    public void setIsDeleted(Boolean isDeleted) { this.isDeleted = isDeleted; }
}
```

**启动类需要开启 JPA Auditing：**

```java
@SpringBootApplication
@EnableJpaAuditing
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

**自动填充创建人/更新人（可选）：**

```java
@Component
public class AuditorAwareImpl implements AuditorAware<Long> {

    @Override
    public Optional<Long> getCurrentAuditor() {
        // 从 SecurityContext 或 ThreadLocal 获取当前用户 ID
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth != null && auth.getPrincipal() instanceof Long userId) {
            return Optional.of(userId);
        }
        return Optional.empty(); // 系统操作时返回空
    }
}
```

### 2.3 业务 Entity 继承示例

```java
@Entity
@Table(name = "conversations")
public class Conversation extends BaseEntity {

    @Column(name = "user_id", nullable = false)
    private Long userId;

    @Column(name = "title", nullable = false, length = 200)
    private String title;

    // 不需要再定义 id, createdTime 等公共字段
}
```

### 2.4 Flyway 迁移脚本示例

```sql
-- V1__create_base_tables.sql

CREATE TABLE conversations (
    id              BIGINT UNSIGNED NOT NULL COMMENT '主键（雪花算法）',
    user_id         BIGINT UNSIGNED NOT NULL COMMENT '用户 ID',
    title           VARCHAR(200)    NOT NULL COMMENT '对话标题',
    created_time    DATETIME(3)     NOT NULL DEFAULT CURRENT_TIMESTAMP(3) COMMENT '创建时间',
    updated_time    DATETIME(3)     NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3) COMMENT '更新时间',
    creator_id      BIGINT UNSIGNED DEFAULT NULL COMMENT '创建人 ID',
    updater_id      BIGINT UNSIGNED DEFAULT NULL COMMENT '更新人 ID',
    is_deleted      TINYINT(1)      NOT NULL DEFAULT 0 COMMENT '逻辑删除：0=未删除，1=已删除',
    PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='对话表';

CREATE TABLE messages (
    id              BIGINT UNSIGNED NOT NULL COMMENT '主键（雪花算法）',
    conversation_id BIGINT UNSIGNED NOT NULL COMMENT '对话 ID',
    role            VARCHAR(20)     NOT NULL COMMENT '角色：user/assistant/system',
    content         TEXT            NOT NULL COMMENT '消息内容',
    token_count     INT UNSIGNED    DEFAULT 0 COMMENT 'Token 消耗数',
    created_time    DATETIME(3)     NOT NULL DEFAULT CURRENT_TIMESTAMP(3) COMMENT '创建时间',
    updated_time    DATETIME(3)     NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3) COMMENT '更新时间',
    creator_id      BIGINT UNSIGNED DEFAULT NULL COMMENT '创建人 ID',
    updater_id      BIGINT UNSIGNED DEFAULT NULL COMMENT '更新人 ID',
    is_deleted      TINYINT(1)      NOT NULL DEFAULT 0 COMMENT '逻辑删除：0=未删除，1=已删除',
    PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='消息表';
```

---

## 3. 字段约束原则

### 3.1 NOT NULL 判定规则

| 场景 | 约束 | 理由 |
|------|------|------|
| 核心业务字段 | **NOT NULL** | 业务必需的字段不应允许缺失，如用户 ID、对话标题、消息内容 |
| 有明确默认值的字段 | **NOT NULL + DEFAULT** | 如 `is_deleted` 默认 0，`token_count` 默认 0 |
| 可选的业务信息 | **允许 NULL** | 如对话的 `summary` 字段（AI 可能尚未生成摘要） |
| 外键关联字段 | **NOT NULL**（强关联）/ **NULL**（弱关联） | 消息必须属于某个对话（NOT NULL）；对话的 `parent_id` 可能为空（NULL） |
| 系统自动填充字段 | 按业务决定 | `creator_id` 允许 NULL（系统数据无创建人） |

### 3.2 各类型字段约束建议

#### 字符串字段

```sql
-- 推荐：明确长度，使用 utf8mb4
title VARCHAR(200) NOT NULL COMMENT '对话标题'

-- 长文本
content TEXT NOT NULL COMMENT '消息内容'

-- 反面示例
title VARCHAR(255)          -- 错误：255 是懒癌数字，应按实际业务设定
name  VARCHAR(10) DEFAULT '' -- 错误：用空字符串代替 NULL 增加判断复杂度
```

**规则：**
- 短文本用 `VARCHAR(n)`，n 按实际最大长度 + 20% 余量设定
- 长文本用 `TEXT`（64KB）或 `MEDIUMTEXT`（16MB）
- **禁止**使用 `VARCHAR(255)` 作为万能长度
- **禁止**用空字符串 `''` 代替 `NULL`

#### 数值字段

```sql
-- 推荐
token_count  INT UNSIGNED    NOT NULL DEFAULT 0 COMMENT 'Token 数'
sort_order   INT             NOT NULL DEFAULT 0 COMMENT '排序权重'
rating       DECIMAL(3,2)    DEFAULT NULL COMMENT '评分 0.00-5.00'

-- 反面示例
age       INT DEFAULT NULL   -- 错误：年龄有业务含义时应 NOT NULL 或明确允许 NULL 的理由
price     FLOAT              -- 错误：金额必须用 DECIMAL，FLOAT 有精度丢失
count     BIGINT DEFAULT -1  -- 错误：用 -1 表示"未知"不如直接用 NULL
```

**规则：**
- 计数/数量类用 `INT UNSIGNED` 或 `BIGINT UNSIGNED`，默认 0
- 金额/精度敏感字段用 `DECIMAL(p, s)`，**禁止** `FLOAT`/`DOUBLE`
- **禁止**用特殊数值（-1、999）表示"未知"，应使用 `NULL`

#### 日期字段

```sql
-- 推荐
created_time DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)
expire_time  DATETIME(3) DEFAULT NULL COMMENT '过期时间，NULL 表示永不过期'

-- 反面示例
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP  -- 错误：TIMESTAMP 受时区影响，2038 年溢出
create_time DATETIME DEFAULT '0000-00-00 00:00:00'  -- 错误：零日期无业务含义
```

**规则：**
- 统一使用 `DATETIME(3)`，精确到毫秒
- **禁止**使用 `TIMESTAMP`（时区敏感、2038 年溢出）
- **禁止**使用零日期 `'0000-00-00'`

#### 枚举/状态字段

```sql
-- 推荐：使用 VARCHAR 存储枚举值，加 CHECK 约束
role VARCHAR(20) NOT NULL COMMENT '角色'
CHECK (role IN ('user', 'assistant', 'system'))

status VARCHAR(30) NOT NULL DEFAULT 'ACTIVE' COMMENT '状态'
CHECK (status IN ('ACTIVE', 'ARCHIVED', 'DELETED'))

-- 反面示例
role   TINYINT NOT NULL COMMENT '角色：0=user,1=assistant'  -- 错误：魔法数字，可读性差
status INT DEFAULT 1  -- 错误：状态用数字，新增状态时需查文档
```

**规则：**
- 枚举字段用 `VARCHAR` 存储字符串值，**禁止**用数字编码（魔法数字）
- 添加 `CHECK` 约束保证数据完整性
- 字段名用 `status`/`role`/`type` 等语义化命名

#### 外键字段

```sql
-- 推荐
user_id         BIGINT UNSIGNED NOT NULL COMMENT '用户 ID'
conversation_id BIGINT UNSIGNED NOT NULL COMMENT '对话 ID'
parent_id       BIGINT UNSIGNED DEFAULT NULL COMMENT '父对话 ID（NULL 表示顶级）'

-- 必须为外键字段建立索引（见第 4 节）
```

**规则：**
- 外键字段类型必须与被引用表的主键类型完全一致（`BIGINT UNSIGNED`）
- 强关联（消息→对话）设为 `NOT NULL`
- 弱关联/自引用（父对话）允许 `NULL`
- **不在数据库层声明 FOREIGN KEY 约束**（由应用层保证引用完整性，避免分布式场景下的锁问题）

### 3.3 默认值使用原则

| 原则 | 说明 |
|------|------|
| 数据库层设置默认值 | 时间字段（`CURRENT_TIMESTAMP`）、逻辑删除标记（`0`）、计数字段（`0`） |
| 应用层设置默认值 | 业务相关的默认值（如对话标题默认"新对话"、模型默认"gpt-4"） |
| 禁止混用 | 同一字段的默认值不要同时在数据库和应用层定义，以一处为准 |

### 3.4 常见约束设计错误

| 错误 | 后果 | 正确做法 |
|------|------|----------|
| 所有字段都允许 NULL | 业务逻辑中充斥 null 检查，NPE 风险高 | 核心字段 NOT NULL，仅真正可选的字段允许 NULL |
| 用空字符串/0/-1 代替 NULL | 语义模糊，无法区分"未设置"和"设置为空" | 允许 NULL 就真正用 NULL |
| 字符串字段不设长度上限 | 恶意输入导致存储溢出 | 所有 VARCHAR 明确长度 |
| 金额使用 FLOAT/DOUBLE | 精度丢失，财务计算错误 | 使用 DECIMAL |
| 状态字段用 TINYINT 数字编码 | 代码中魔法数字，新增状态需改多处 | 使用 VARCHAR + CHECK 约束 |
| 数据库层声明 FOREIGN KEY | 分布式场景下产生锁竞争，迁移困难 | 应用层保证引用完整性，数据库层只建索引 |

---

## 4. 索引策略

### 4.1 应该添加索引的场景

| 场景 | 说明 | 示例 |
|------|------|------|
| 高频 WHERE 条件字段 | 经常作为查询条件的字段 | `user_id`、`conversation_id` |
| 外键字段 | 所有逻辑外键字段必须建索引 | `messages.conversation_id` |
| ORDER BY 排序字段 | 经常用于排序的字段 | `created_time` |
| 唯一约束字段 | 业务上不允许重复的字段 | `users.email` |
| 联合查询的过滤字段 | 多条件组合查询中的字段 | `(user_id, is_deleted)` |

### 4.2 不应该添加索引的场景

| 场景 | 说明 | 示例 |
|------|------|------|
| 低基数列 | 区分度极低的字段，索引无意义 | `is_deleted`（只有 0 和 1） |
| 频繁更新的字段 | 每次更新都要维护索引，写入性能下降 | `updated_time` |
| 小表（< 1000 行） | 全表扫描比索引更快 | 配置表、字典表 |
| TEXT/BLOB 字段 | 无法直接建索引（需前缀索引或全文索引） | `content` |
| 已包含在联合索引中的前缀列 | 单独建索引冗余 | 已有 `(a, b, c)` 索引，不需要单独的 `a` 索引 |

### 4.3 AI 对话应用索引设计

#### 用户表（users）

```sql
-- V2__add_indexes.sql

-- 邮箱登录：唯一索引
ALTER TABLE users ADD UNIQUE INDEX uk_email (email);
```

#### 对话表（conversations）

```sql
-- 典型查询：SELECT * FROM conversations WHERE user_id = ? AND is_deleted = 0 ORDER BY updated_time DESC
-- 联合索引：user_id + is_deleted + updated_time（覆盖常见查询）
ALTER TABLE conversations ADD INDEX idx_user_deleted_updated (user_id, is_deleted, updated_time);
```

**索引设计理由：**
- `user_id` 放在最左（等值查询，区分度高）
- `is_deleted` 放在第二位（等值过滤，虽然基数低但配合 user_id 可大幅缩小范围）
- `updated_time` 放在最后（范围排序，利用索引有序性避免 filesort）

#### 消息表（messages）

```sql
-- 典型查询 1：SELECT * FROM messages WHERE conversation_id = ? AND is_deleted = 0 ORDER BY created_time ASC
ALTER TABLE messages ADD INDEX idx_conversation_deleted_created (conversation_id, is_deleted, created_time);

-- 典型查询 2：按用户统计消息数
-- SELECT COUNT(*) FROM messages m JOIN conversations c ON m.conversation_id = c.id WHERE c.user_id = ?
-- 通过 conversation_id 索引 + conversations 的 user_id 索引即可完成，无需额外索引
```

#### Token 用量表（token_usage）

```sql
-- 典型查询：按用户 + 日期范围统计
-- SELECT SUM(token_count) FROM token_usage WHERE user_id = ? AND created_time BETWEEN ? AND ?
ALTER TABLE token_usage ADD INDEX idx_user_created (user_id, created_time);
```

### 4.4 联合索引最左前缀原则

```
索引定义：(a, b, c)

✅ 能使用索引的查询：
  WHERE a = 1
  WHERE a = 1 AND b = 2
  WHERE a = 1 AND b = 2 AND c = 3
  WHERE a = 1 AND c = 3          -- 使用 a 部分，c 无法使用索引

 不能使用索引的查询：
  WHERE b = 2
  WHERE b = 2 AND c = 3
  WHERE c = 3
```

**规则：**
- 联合索引的字段顺序 = 查询中**等值条件字段**在前，**范围/排序字段**在后
- 区分度高的字段放左边（如 `user_id` > `is_deleted`）
- 如果查询模式多样，宁可建多个短索引，不要建一个过长的联合索引

### 4.5 覆盖索引

当查询的所有字段都包含在索引中时，MySQL 无需回表查询数据行，称为"覆盖索引"。

```sql
-- 场景：列表页只需显示对话标题和更新时间
-- SELECT id, title, updated_time FROM conversations WHERE user_id = ? AND is_deleted = 0

-- 覆盖索引：将 title 加入联合索引
ALTER TABLE conversations ADD INDEX idx_user_deleted_updated_title (user_id, is_deleted, updated_time, title);
```

**使用建议：**
- 列表查询（只返回少量字段）优先考虑覆盖索引
- 不要为了覆盖索引而过度增加索引列（索引维护成本上升）
- `SELECT *` 无法利用覆盖索引

### 4.6 Flyway 索引迁移脚本完整示例

```sql
-- V2__add_indexes.sql

-- ===== 用户表索引 =====
ALTER TABLE users ADD UNIQUE INDEX uk_email (email);

-- ===== 对话表索引 =====
-- 用户对话列表（按更新时间倒序）
ALTER TABLE conversations ADD INDEX idx_user_deleted_updated (user_id, is_deleted, updated_time);

-- ===== 消息表索引 =====
-- 会话消息列表（按创建时间正序）
ALTER TABLE messages ADD INDEX idx_conversation_deleted_created (conversation_id, is_deleted, created_time);

-- ===== Token 用量表索引 =====
-- 用户用量统计（按日期范围）
ALTER TABLE token_usage ADD INDEX idx_user_created (user_id, created_time);
```

---

## 5. Code Review 检查清单

### 主键

- [ ] 主键类型为 `BIGINT UNSIGNED`，由雪花算法在应用层生成
- [ ] 未使用 `@GeneratedValue`
- [ ] 主键字段标记 `updatable = false`

### 公共字段

- [ ] 表包含全部 6 个公共字段（`id`, `created_time`, `updated_time`, `creator_id`, `updater_id`, `is_deleted`）
- [ ] 时间字段使用 `DATETIME(3)` 而非 `TIMESTAMP`
- [ ] `is_deleted` 为 `TINYINT(1) NOT NULL DEFAULT 0`
- [ ] Entity 继承了 `BaseEntity` 基类
- [ ] 启动类标注了 `@EnableJpaAuditing`

### 字段约束

- [ ] 核心业务字段均为 `NOT NULL`
- [ ] 字符串字段明确了长度（禁止 `VARCHAR(255)` 万能长度）
- [ ] 金额字段使用 `DECIMAL` 而非 `FLOAT`/`DOUBLE`
- [ ] 枚举/状态字段使用 `VARCHAR` + `CHECK` 约束，未使用数字编码
- [ ] 外键字段类型与引用表主键类型一致（`BIGINT UNSIGNED`）
- [ ] 未使用空字符串/特殊数字代替 `NULL`
- [ ] 未使用零日期 `'0000-00-00'`

### 索引

- [ ] 所有逻辑外键字段已建立索引
- [ ] 高频查询字段已建立索引
- [ ] 联合索引字段顺序：等值字段在前，范围/排序字段在后
- [ ] 未对低基数独立列（如单独的 `is_deleted`）建索引
- [ ] 未对频繁更新的字段（如 `updated_time`）单独建索引
- [ ] 唯一约束使用 `UNIQUE INDEX` 而非 `FOREIGN KEY`
- [ ] 索引命名规范：`uk_` 前缀表示唯一索引，`idx_` 前缀表示普通索引

### Flyway

- [ ] 迁移脚本文件名遵循 `V{version}__{description}.sql` 格式
- [ ] 脚本幂等（可重复执行不报错）
- [ ] 每个脚本只包含一个逻辑变更
- [ ] 已提交的脚本不可修改（新版本用新脚本）
