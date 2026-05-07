# OpenClaw Chat History Backup

本仓库用于备份所有 OpenClaw Agent 的聊天记录。

## 备份内容

| Agent | 会话文件数 | 说明 |
|-------|-----------|------|
| main | 5 个会话 | 主 Agent |
| mahuan | 3 个会话 | mahuan Agent |
| shunyi | 1 个会话 | shunyi Agent |
| baixing | 4 个会话 | baixing Agent (备份目录) |
| renwu | 1 个会话 | renwu Agent (备份目录) |

## 文件结构

```
.
├── main/           # main Agent 会话
│   ├── sessions.json
│   └── *.jsonl
├── mahuan/         # mahuan Agent 会话
│   ├── sessions.json
│   └── *.jsonl
├── shunyi/         # shunyi Agent 会话
│   ├── sessions.json
│   └── *.jsonl
├── baixing/        # baixing Agent 会话 (来自备份目录)
│   ├── sessions.json
│   └── *.jsonl
├── renwu/          # renwu Agent 会话 (来自备份目录)
│   ├── sessions.json
│   └── *.jsonl
└── README.md
```

## 文件格式

- `sessions.json` - 会话索引，包含所有会话的元数据
- `*.jsonl` - 具体会话内容，每行一个 JSON 对象

## 备份时间

- 首次备份：2026-05-07

## 恢复方法

将对应 Agent 目录下的文件复制回 `~/.qclaw/agents/<agent-name>/sessions/` 即可。
