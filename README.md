# MiniPowers

MiniPowers 是一个轻量的 skill marketplace，只包含两个中文 skill：

- `mini-plan`：把明确、可行的代码目标整理为精确的 tabbed HTML plan；复杂场景可增加维度 tab
  和折叠详情。
- `mini-work`：严格选择并执行一个 active plan，完成后归档到 `done`，不可行时归档到 `archive`。

## 适用范围

MiniPowers 只用于至少包含一项源代码、接口/头文件或测试源文件修改的软件 implementation。

不要用于纯文档、Word/PowerPoint/Excel/PDF、架构图、图片、翻译、改写、排版、研究、摘要、数据整理、
配置或协作内容任务。源代码任务可以附带直接相关的文档或配置更新，但非代码改动不能是 plan 的全部内容。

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

先调用 `mini-plan` 并给出 feature、bug fix 或其他包含源代码修改的实现目标。生成的文件位于当前项目：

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

## 复杂 plan

新生成的 version 2 plan 固定包含 Overview 与 Changes 两个 tab，并可在两者之间增加任意数量的
scenario/dimension tab。状态矩阵、failure catalog、模块接口组和 rollout 细节可以折叠展开。
tab 支持 keyboard 与 URL hash，HTML 不依赖外部资源；打印时会展开所有 tab 和折叠内容。

`mini-work` 同时兼容旧 version 1 plan，并会读取未选中 tab 与关闭折叠区块中的全部内容。
