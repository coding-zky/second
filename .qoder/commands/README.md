# 命令系统

本目录包含 OpenSpec 工作流的对话命令定义。

## 目录结构

```
commands/
├── INDEX.md           # 命令索引（入口文件）
├── README.md          # 本文件
├── QUICK-REFERENCE.md # 快速参考卡片
└── opsx/              # OpenSpec 核心命令
    ├── explore.md     # 探索需求
    ├── propose.md     # 提出变更
    ├── apply.md       # 实现功能
    └── archive.md     # 归档变更
```

## 使用方式

在对话中输入对应的命令即可触发工作流：

```
/opsx:explore          # 探索需求
/opsx:propose <名称>   # 创建变更提案
/opsx:apply            # 实现任务
/opsx:archive          # 归档变更
```
