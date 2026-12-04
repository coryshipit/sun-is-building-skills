# PROJECT_DOCS_GUIDE_LITE

> 面向个人项目、小型开源项目、MVP 和 AI Coding 项目的轻量文档规范。
> 目标不是记录项目发生过的一切，而是让开发者或 Agent 每次进入仓库时，都能快速恢复最重要的项目上下文。

## 文档体系

项目只维护三份核心文档：

```text
docs/
├── mission.md
├── tech-stack.md
└── roadmap.md
```

三份文档分别回答三个问题：

| 文档 | 核心问题 | 职责 |
| --- | --- | --- |
| `mission.md` | Why / What | 为什么做、为谁做、解决什么、做到什么范围 |
| `tech-stack.md` | How | 用什么实现、如何组织、有哪些长期工程约束 |
| `roadmap.md` | Now / Next | 当前做到哪里、正在做什么、下一步做什么 |

`README.md` 仍作为公开仓库入口，但不承担完整的项目决策、技术规范或开发进度记录。

---

## `docs/mission.md`

### 作用

Mission 是项目最稳定的产品上下文。

它应该让第一次进入项目的人或 Agent 快速理解：

- 项目解决什么问题；
- 目标用户是谁；
- 核心价值是什么；
- 当前产品范围是什么；
- 哪些事情明确不做；
- 做产品决策时需要长期遵循哪些原则。

### 适合写入

产品定位、问题定义、目标用户、核心场景、核心价值、Scope、Non-goals、产品原则、当前阶段的成功标准。

### 不适合写入

具体代码结构、依赖版本、构建命令、开发 TODO、Bug 流水账、阶段性进度。

### 模板

```markdown
# Mission

## Project

项目名称与一句话定义。

## Problem

这个项目试图解决什么具体问题？

## Target Users

主要面向哪些用户或使用场景？

## Core Value

项目最重要的价值是什么？

## Scope

当前承诺解决：

- ...
- ...
- ...

## Product Principles

长期遵循的产品原则：

- ...
- ...
- ...

## Non-goals

当前明确不解决：

- ...
- ...
- ...

## Success

当前阶段达到什么状态即可认为成功？

- ...
```

---

## `docs/tech-stack.md`

### 作用

Tech Stack 是项目长期有效的工程上下文。

它应该让开发者或 Agent 快速知道：

- 使用什么语言、框架和主要依赖；
- 项目如何组织；
- 核心模块如何协作；
- 数据和外部接口如何处理；
- 如何开发、测试、构建和发布；
- 哪些工程规则不能随意改变。

### 适合写入

技术栈、架构、目录结构、关键依赖、数据与 API、测试方式、构建与发布方式、长期工程约束。

### 不适合写入

产品愿景、用户价值、功能优先级、临时实验过程、当前开发进度。

### 模板

```markdown
# Tech Stack

## Overview

项目整体技术方案的一句话说明。

## Stack

- Language:
- Framework:
- Runtime:
- UI:
- Storage:
- Testing:
- Build:
- Distribution / Deployment:

## Architecture

核心模块及其职责关系。

## Project Structure

项目主要目录及职责。

## Key Dependencies

只记录对架构或长期维护有明显影响的依赖。

## Data / API

本地数据、外部 API、配置或主要数据流。

## Development

开发环境、启动方式和必要命令。

## Testing

测试策略和必须通过的核心检查。

## Build & Release

构建、打包、版本和发布方式。

## Engineering Rules

长期有效的工程约束：

- ...
- ...
- ...
```

---

## `docs/roadmap.md`

### 作用

Roadmap 是三份文档中变化最频繁的一份，用来恢复项目当前状态。

它应该回答：

- 当前版本或阶段是什么；
- 已完成哪些重要事项；
- 正在推进什么；
- 下一步最重要的工作是什么；
- 哪些功能已经确认，但暂时放到 Later；
- 当前有哪些已知限制。

Roadmap 记录的是**有决策价值的进度**，不是每日开发日志。

### 适合写入

Current Status、Completed、In Progress、Next、Later、Milestones、Known Limitations。

### 不适合写入

完整 PRD、详细技术设计、长期工程规则、每日 commit 流水账。

### 模板

```markdown
# Roadmap

## Current Status

- Current version:
- Current stage:
- Last updated:

一句话描述项目当前状态。

## Completed

- [x] ...
- [x] ...

## In Progress

- [ ] ...

## Next

- [ ] ...
- [ ] ...

## Later

- ...
- ...

## Known Limitations

- ...
- ...

## Milestones

### MVP / v0.x

Goal:

- ...

Done when:

- [ ] ...
- [ ] ...

### v1.0

Goal:

- ...
```

---

## 核心边界原则

发生决策时，只需要判断它回答的是哪个问题：

**Why / What → Mission**

产品目标、用户、范围或长期产品原则发生变化时，更新 `mission.md`。

**How → Tech Stack**

技术选型、架构、目录、测试、构建、部署或工程规则成为长期决策时，更新 `tech-stack.md`。

**Now / Next → Roadmap**

功能完成、进入开发、改变优先级、形成新里程碑或发现当前限制时，更新 `roadmap.md`。

不要把同一规则复制到三个文件中。

临时信息默认留在 Roadmap；如果后来变成长期产品或工程规则，再移动到 Mission 或 Tech Stack。

---

## Agent 使用规则

Agent 第一次进入项目或需要恢复上下文时，按以下顺序读取：

```text
1. docs/mission.md
2. docs/tech-stack.md
3. docs/roadmap.md
```

读取后应分别确认：

- **Mission**：我要实现的东西是否符合项目目标和范围？
- **Tech Stack**：我的实现是否符合已有架构和工程约束？
- **Roadmap**：当前最应该推进的任务是什么？

开发过程中：

- 不要为了实现方便自行改变 Mission；
- 不要绕过 Tech Stack 中已经确定的长期工程约束；
- 完成具有阶段意义的工作后，更新 Roadmap；
- 新的长期规则应进入对应文档，不要只留在聊天上下文；
- 如果代码与文档冲突，应明确指出冲突，而不是静默猜测。

---

## README 的边界

对于开源项目，`README.md` 负责公开展示和使用说明，例如：

项目简介、Screenshot / Demo、功能概览、安装方式、使用方法、License、Contribution，以及指向 `docs/` 的进一步说明。

README 不应成为三份核心文档的重复副本。

如果某些产品判断或内部计划不适合公开，可以只公开 README 和适合公开的文档内容，在本地或私有环境保留完整版本。

---

## 最小使用原则

小项目不需要为了“文档完整”而写很多内容。

只要三份文档能够稳定回答下面三个问题，就已经足够：

> **Mission:** 我们为什么做这个项目，它为谁解决什么问题？

> **Tech Stack:** 这个项目如何实现，有哪些技术约束不能随意改变？

> **Roadmap:** 目前做到哪里，下一件最重要的事情是什么？

这套体系的目标是维护**未来继续开发时真正需要恢复的上下文**，而不是保存所有历史过程。

文档越少，职责边界越要清楚。
