---
name: mini-plan
description: 仅当用户要规划 feature、bug fix 或其他包含源代码/测试代码修改的软件实现任务，并希望在改代码前形成精确 plan 时使用；不要用于文档、Office 文件、架构图、翻译、研究或其他非代码任务
---

# Mini Plan

## 目标

把一个明确、可行且至少包含一项源代码修改的软件实现任务整理为一个可直接打开的 tabbed HTML plan。简单任务只使用
Overview 与 Changes 两个必选 tab；复杂但连贯的任务增加 scenario/dimension tab，并可用折叠区块
承载详细接口、状态矩阵和边界场景。此 skill 只研究和写 plan，不 implement 代码。

## 适用范围

MiniPowers 只服务于**源代码 implementation**。一个任务只有在预期改动至少包含一个实现源文件、接口/
头文件或测试源文件时，才属于本 skill 的范围。

以下任务不使用 `mini-plan`：

- 仅修改 Word、PowerPoint、Excel、PDF、Markdown、设计规格或其他文档。
- 仅创建或修改架构图、流程图、图片、视频或其他媒体。
- 仅进行翻译、改写、排版、摘要、研究、评审、数据整理或文件转换。
- 仅修改项目管理内容、issue、PR 描述、邮件、会议材料或其他协作内容。
- 仅修改配置、清单、数据、提示词或自动化定义，而不包含源代码或测试代码改动。

一个源代码任务可以附带必要的文档或配置更新，但 plan 必须至少包含一项源代码或测试代码改动，且附带
改动必须直接服务于该 implementation。任务复杂、包含技术架构或发生在代码仓库中，都不能替代这一条件。
非代码任务应直接使用适合该内容类型的工具和工作流，不创建 `minipowers/` plan。

## 接口改动

以下内容属于**接口改动**：

- 类型的新增、删除、重命名或结构变动。
- 数据定义的新增、删除、重命名、字段变动、约束变动。
- 函数、方法或可调用 API 的名称、参数、参数类型、默认值、返回类型、错误契约等接口变动。

以下内容**不属于接口改动**：

- 函数或方法内部的实现。
- `namespace` 调整。
- header include、import、using 等模块可见性调整。

`namespace`、header include、import、using 等内容不写入 plan。

## Hard gates

1. 任务不包含源代码、接口/头文件或测试源文件改动时，拒绝执行，不创建 plan。
2. 用户没有给出具体代码目标时，拒绝执行，不创建 plan。
3. 目标明确不可行时，说明原因并拒绝执行，不创建 plan。
4. 未完成必要的技术决策确认前，不创建最终 plan。
5. 不 implement 代码。
6. plan 中不出现 compile、build、test、验证命令或相关步骤。只有当目标本身是新增、删除或修改 test 内容时，才把对应 test 文件当普通改动文件描述；仍不写运行 test 的步骤。

## 状态流程

```dot
digraph mini_plan {
    "收到用户目标" [shape=box];
    "包含源代码改动且目标具体可行?" [shape=diamond];
    "拒绝且不创建 plan" [shape=doublecircle];
    "检查项目上下文" [shape=box];
    "存在未确认且有多种明显选择的技术决策?" [shape=diamond];
    "一次询问一个具体决策" [shape=box];
    "用户已选择?" [shape=diamond];
    "整理目标与修改范围" [shape=box];
    "接口改动已精确到最终定义?" [shape=diamond];
    "补充研究或继续询问" [shape=box];
    "函数内部改动已列出每一处位置和目的?" [shape=diamond];
    "生成 tabbed HTML" [shape=box];
    "自检通过?" [shape=diamond];
    "修正 plan" [shape=box];
    "保存 active plan" [shape=box];
    "询问是否打开 HTML" [shape=diamond];
    "使用 default browser 打开 HTML" [shape=doublecircle];
    "结束" [shape=doublecircle];

    "收到用户目标" -> "包含源代码改动且目标具体可行?";
    "包含源代码改动且目标具体可行?" -> "拒绝且不创建 plan" [label="no"];
    "包含源代码改动且目标具体可行?" -> "检查项目上下文" [label="yes"];
    "检查项目上下文" -> "存在未确认且有多种明显选择的技术决策?";
    "存在未确认且有多种明显选择的技术决策?" -> "一次询问一个具体决策" [label="yes"];
    "一次询问一个具体决策" -> "用户已选择?";
    "用户已选择?" -> "一次询问一个具体决策" [label="no / 继续澄清"];
    "用户已选择?" -> "检查项目上下文" [label="yes / 记录选择"];
    "存在未确认且有多种明显选择的技术决策?" -> "整理目标与修改范围" [label="no"];
    "整理目标与修改范围" -> "接口改动已精确到最终定义?";
    "接口改动已精确到最终定义?" -> "补充研究或继续询问" [label="no"];
    "补充研究或继续询问" -> "接口改动已精确到最终定义?";
    "接口改动已精确到最终定义?" -> "函数内部改动已列出每一处位置和目的?" [label="yes"];
    "函数内部改动已列出每一处位置和目的?" -> "补充研究或继续询问" [label="no"];
    "函数内部改动已列出每一处位置和目的?" -> "生成 tabbed HTML" [label="yes"];
    "生成 tabbed HTML" -> "自检通过?";
    "自检通过?" -> "修正 plan" [label="no"];
    "修正 plan" -> "自检通过?";
    "自检通过?" -> "保存 active plan" [label="yes"];
    "保存 active plan" -> "询问是否打开 HTML";
    "询问是否打开 HTML" -> "使用 default browser 打开 HTML" [label="yes"];
    "询问是否打开 HTML" -> "结束" [label="no"];
}
```

终态只能是“拒绝且不创建 plan”“使用 default browser 打开 HTML”或“结束”。

## 执行方法

### 1. 判断目标

目标必须至少说明期望改变的行为或需要修复的问题，属于当前代码库可执行的软件实现任务，并且最终文件清单
至少包含一个源代码、接口/头文件或测试源文件。把明显独立的多个目标拆开；一个 plan 只覆盖一个连贯目标。

以下情况直接拒绝：

- 任务只涉及文档、Office 文件、架构图、媒体、翻译、研究、排版、数据整理、配置或协作内容，没有源代码或测试代码改动。
- 只有“优化一下”“看看代码”等没有成功条件的描述。
- 依赖不存在且无法获得的系统、数据或权限。
- 需求内部冲突，且用户不愿选择解决方式。
- 在当前代码库和约束内明确无法实现。

### 2. 检查上下文

在提问和写 plan 前，读取当前代码库的结构、相关实现、调用关系和已有约定。只研究目标相关范围，不做无关重构。

### 3. 确认技术决策

当一个未说明的决策同时满足以下条件时，必须询问用户：

- 存在至少两种明显可行的方案。
- 方案会改变接口、数据定义、架构边界、兼容性或用户可见行为。

每次只问一个决策。给出具体选项及关键 trade-off，让用户选择；不要把自己的偏好当成用户决定。如果用户的回答引出下一个独立决策，再单独询问。

不需要询问纯实现细节：已有代码约定已唯一决定的写法、局部变量名、等价的内部控制流等。

### 4. 锁定修改范围

先列出全部 create、modify、delete 文件，再写内容：

- **接口改动**：在 Overview 或一个 scenario tab 的 interface table 中给出唯一 canonical 定义，
  包含最终名称、完整类型、字段、参数顺序、默认值、返回值和错误契约。Changes item 只引用对应
  `data-interface-id`，不复制定义。Canonical 定义必须能与未来 implementation 逐字或语义等价
  对照，不能使用“类似”“大概”“按需”等模糊词。
- **函数内部实现**：列出每一处修改位置。位置至少包含文件路径和 symbol；需要改同一 symbol 的多个分支时，分别写明分支/代码段及目的。
- **新增文件**：说明职责、包含的接口和被谁使用。
- **删除文件**：说明删除对象及相关调用如何处理。
- **架构图**：画出当前修改范围内的模块、依赖方向和数据流；明确标记要修改的模块以及接口/定义。
- 忽略 `namespace`、header include、import、using 等模块可见性细节。

如果目标复杂但仍是一个连贯交付，可以按场景、子系统、状态模型、数据流或 rollout 维度增加 tab，
不能为了维持固定 tab 数量而压缩或省略内容。只有多个目标可独立交付、没有共同完成条件时才要求拆成多个
plan。额外 tab 只组织同一个 plan 的描述，不允许借此合并互不依赖的任务。

### 5. 生成 HTML

确保项目根目录存在：

```text
minipowers/
  done/
  archive/
```

读取同目录的 `plan-template.html`，保持其 metadata、tab 结构、`data-*` 属性、standalone
JavaScript 和 print 样式。替换全部示例内容，不得留下占位符。简单任务删除示例 scenario tab；
复杂任务复制 scenario tab，并为每个 tab 提供唯一、稳定的 slug。

文件名必须是：

```text
minipowers/plan_YYYYMMDD_HHMM_some_meaningful_plan_title.html
```

- 时间使用用户当前本地时间。
- title 使用有意义的英文小写 `snake_case`，不能使用 `untitled`、`misc`、`update` 等空泛名称。
- 新 plan 的 `minipowers-plan-status` 必须是 `active`。
- 新 plan 的 `minipowers-plan-version` 必须是 `2`。
- HTML 必须完全 standalone，可直接打开；不得依赖 CDN、外部 CSS、外部 JavaScript 或网络字体。
- 架构图使用 inline SVG 或纯 HTML/CSS，不使用外部渲染器。
- tab button 的 `data-tab-target`、`aria-controls` 与对应 panel 的 `data-page`、`id` 必须一一匹配。
- 完整 HTML 中每个 `id` 必须唯一。复制 scenario template 时，tab、panel、SVG title/desc、
  marker 和全部引用 ID 都必须包含该 scenario slug。
- Overview 必须是第一个 tab，Changes 必须是最后一个 tab。中间 tab 使用
  `data-page="scenario-<lowercase-kebab-slug>"` 和 `data-page-kind="scenario"`。
- tab 切换必须支持 mouse、Left/Right、Home/End、URL hash 和正确的 `aria-selected`/`hidden`
  状态；打印时输出全部 tab。
- 复杂内容使用原生 `<details data-collapsible>` 与 `<summary>`。折叠只改变显示，不得省略
  interface、change、constraint 或 expected behavior；打印时展开全部 details。

## Tab 内容合同

### 必选 tab：Overview

严格按以下顺序：

1. plan 标题、生成时间和目标摘要。
2. 简洁目标列表；允许两级子目标，不允许第三级。
3. 当前修改范围的架构图，标记：
   - `[修改]` 模块。
   - `[新增]` / `[删除]` 模块。
   - `[接口]` 类型、数据定义、函数接口。
4. 全局接口改动表，或指向 scenario tab 中接口表的完整索引。每个接口使用带稳定
   `data-interface-id` 的 `<tr>`，可见内容严格只有“位置”和“最终定义”两列；“位置”使用较窄列，
   “最终定义”使用主要宽度。ID 只保留在 `data-interface-id`，不要为 ID 或兼容性/调用方影响生成
   可见列或单独字段。没有接口改动时明确写“无接口改动”，不能省略该区块。

### 可选 tab：Scenario / Dimension

每个 scenario tab 只描述一个明确维度，并按以下顺序包含：

1. tab 标题、该维度摘要，以及它与总目标的关系。
2. 此维度的 invariants、states、actors、data flow、failure modes 或 rollout constraints。
3. 此维度的架构图、状态图、时序图或数据表；只保留真正解释该维度所需的视图。
4. 此维度独占的接口改动表。接口 ID 在完整 plan 中全局唯一；一个接口只能完整定义一次，其他 tab
   只能引用其 ID。
5. 对应的 `data-change-ref`，明确该维度由 Changes tab 中哪些改动项实现。Scenario tab 中不能
   出现 `data-change-id`。

较长的状态矩阵、failure catalog、compatibility table 和逐文件接口组放进
`<details data-collapsible>`。默认展开最重要的一个区块，其余区块可折叠。不能把目标摘要、关键
架构图或 change-ID 映射只放在默认关闭的区块中。

### 必选 tab：Changes

每个改动项必须有稳定 ID，并包含：

- 操作：create、modify 或 delete。
- 精确文件路径。
- 精确位置：symbol、类型、字段或文件区段。
- 改动内容和目的。
- 接口改动的 canonical `data-interface-id` 引用；没有则写“无”。
- 函数内部实现的每一处位置和目的；没有则写“无”。

清单顺序就是 `mini-work` 的默认执行顺序。

Changes tab 是唯一的执行顺序来源。Scenario tab 不能复制 change item；它只通过
`data-change-ref="C01 C02"` 或可见的 change-ID 列表引用 Changes 中的全局条目。

## 自检

保存前逐项检查：

- 文件名、时间和 title 格式正确。
- Overview 是第一个 tab，Changes 是最后一个 tab，scenario slug 与 tab/panel 映射唯一。
- 简单任务只保留两个必选 tab；复杂任务的每个 scenario tab 都是一个连贯维度。
- 所有目标需求都有对应改动项。
- Changes 至少包含一个源代码、接口/头文件或测试源文件改动；不存在纯文档、纯配置或纯内容 plan。
- 所有改动文件都出现在某个架构图或改动清单中。
- 每个接口改动只在一个 interface table 中具有 canonical 完整最终定义；Changes item 引用真实
  interface ID，不复制接口定义。
- 每个函数内部改动都包含每一处位置和目的。
- 每个 scenario tab 都引用至少一个真实 change ID，引用目标存在且不重复定义 change item。
- 每个 `<details data-collapsible>` 都有非空 `<summary>`，折叠内容在 print 中会展开。
- tab 支持 keyboard、hash、ARIA 与无网络 standalone 运行。
- 没有 `namespace`、header include、import、using 细节。
- 没有 compile、build、test 或验证步骤；目标本身修改 test 时，只描述 test 文件内容。
- 没有 TBD、TODO、placeholder、待定、按需、类似处理等模糊内容。
- HTML 无外部依赖，可以直接打开。

任何一项不通过都先修正，再保存。

## 完成回复

1. 报告 plan 已生成及其路径。
2. 询问用户是否需要现在打开 HTML，只提供 yes / no 两个动作。
3. 用户选择 yes 时，使用操作系统的 default browser 打开生成的 HTML，然后结束。
4. 用户选择 no 时，直接结束。

不要开始 implement，也不要自动调用 `mini-work`。
