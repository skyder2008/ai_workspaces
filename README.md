# Workspace Rules

本仓库用于在多台设备之间同步 AI 协作规则文件。

## 文件说明

| 文件 | 作用域 | 何时读取 |
| --- | --- | --- |
| `AGENTS.md` | 全局规则 | 任何时候 |
| `rules/solution-rules.md` | 方案目录规则 | 新建方案时 |
| `rules/plan-rules.md` | 方案计划规则 | 做计划类工作前 |
| `rules/implement-rules.md` | 方案实现规则 | 做实现类工作前 |
| `rules/tech-stack-rules.md` | 技术栈默认规则 | 做实现类工作前，与 `rules/implement-rules.md` 一起读 |

层级关系：`AGENTS.md` 是全局规则，位于工作区根目录；四个 scoped 规则文件位于 `rules/` 目录，与全局规则同时生效；两者冲突时以 `AGENTS.md` 为准，并需要向用户指出冲突。

## 共同约定

- 规则内容一律用英文书写。
- 每条规则以日期开头，格式 `YYYY-MM-DD`。
- 修改任何规则文件后，必须在回复中告知用户改了什么。

## 同步方法

首次在新设备上获取：

```bash
git clone <仓库地址> <工作区目录>
```

之后拉取最新规则：

```bash
git pull
```

修改规则后推送：

```bash
git add .
git commit -m "docs: <说明本次规则变更>"
git push
```

## 不纳入版本控制的内容

`.gitignore` 采用白名单方式：工作区根目录下除 `AGENTS.md`、`README.md`、`.gitignore` 和 `rules/` 目录之外，其他内容一律不跟踪，包括 `solutions/`（方案目录）、`.workbuddy/`（本机工作记忆）、`.agents/`（本地技能）。

新建方案目录时无需手动配置，会自动被忽略。`rules/` 目录整体纳入跟踪，因此在该目录下新增规则文件不需要改 `.gitignore`。

## 目录结构

```
<工作区>/
├── AGENTS.md          全局规则
├── README.md
├── rules/             scoped 规则文件
│   ├── solution-rules.md
│   ├── plan-rules.md
│   ├── implement-rules.md
│   └── tech-stack-rules.md
└── solutions/         方案目录（不纳入版本控制）
    └── <方案名>/
        ├── plan/<方案名>-plan.md
        └── implement/<方案名>-tasks.md
```
