# MiniPowers

MiniPowers 是一个轻量的 skill marketplace，只包含两个中文 skill：

- `mini-plan`：把明确、可行的代码目标整理为精确的两页 HTML plan。
- `mini-work`：严格选择并执行一个 active plan，完成后归档到 `done`，不可行时归档到 `archive`。

## 安装

在 GitHub Copilot CLI 中注册 marketplace 并安装 plugin：

```bash
copilot plugin marketplace add DexterDreeeam/MiniPowers
copilot plugin install minipowers@minipowers-marketplace
```

Claude Code 使用同一份 marketplace metadata：

```bash
/plugin marketplace add DexterDreeeam/MiniPowers
/plugin install minipowers@minipowers-marketplace
```

## 使用

先调用 `mini-plan` 并给出 feature、bug fix 或其他代码任务目标。生成的文件位于当前项目：

```text
minipowers/
  plan_YYYYMMDD_HHMM_some_meaningful_plan_title.html
  done/
  archive/
```

确认 plan 后调用 `mini-work`。它只会执行 `minipowers/` 直属目录中的一个 active plan：

- 顺利完成：移动到 `minipowers/done/`。
- 发现需要未计划的大范围改动：停止并移动到 `minipowers/archive/`。
- 用户主动停止小范围调整：plan 保留在 `minipowers/`，以后可继续。

`done/` 和 `archive/` 不参与 active plan 搜索。
