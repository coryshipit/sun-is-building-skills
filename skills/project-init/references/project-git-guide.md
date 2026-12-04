# PROJECT\_GIT\_GUIDE

> 用途：规范新项目的 Git 初始化、文件追踪边界和后续仓库操作。
> 适用时机：新建仓库、首次提交前、修改 Git 基础文件前。
> 不适用：普通功能开发时无需重复阅读，除非涉及 Git 配置、提交、推送或发布。

## 仓库基础文件

每个新项目在建立文档体系时，还必须检查并创建以下 Git 基础文件：

- .gitignore
- .gitattributes

这两个文件属于仓库工程基线，不承担产品、设计、技术方案或开发进度记录职责。

<!-- wolai-table:{"header":true,"columnWidths":[147,229,367]} -->

| 文件               | 主要作用                          | 创建原则                                    |
| ---------------- | ----------------------------- | --------------------------------------- |
| `.gitignore`     | 防止本地配置、敏感信息、依赖、缓存和构建产物进入版本控制  | 先检查技术栈和部署方式，再使用基础规则并补充项目专属规则            |
| `.gitattributes` | 统一文本换行符、声明二进制文件并减少跨平台无意义 diff | 默认使用通用模板，文本统一为 LF，明确的 Windows 脚本使用 CRLF |

## 创建和修改原则

- 新仓库应在首次提交前创建 `.gitignore` 和 `.gitattributes`。
- 如果文件已经存在，必须先阅读现有内容，再合并缺失规则，不得直接覆盖。
- `.gitignore` 必须根据项目实际技术栈调整，不要复制与项目无关的语言或框架规则。
- 不得忽略源码、锁文件、正式文档、必要配置、数据库迁移或需要发布的静态资源。
- `.env.example` 等不含密钥的配置示例应保留在版本控制中。
- `reference/` 只有在明确作为本地讨论材料、不准备进入仓库时才加入忽略规则。
- `.gitattributes` 应尽量保持跨项目稳定，只有项目出现特殊文件类型时才补充。
- 已存在提交历史的仓库新增 `.gitattributes` 后，如需执行 `git add --renormalize .`，可能造成大范围文件变更，不得在已有提交历史的仓库中自动执行；必须先获得明确授权。

## 文件模板

## .gitignore 建议模板

这是一个安全基础模板，Agent 可以根据具体项目补充：

```text
# Local environment and secrets
.env
.env.*
!.env.example
!.env.*.example

# Logs and temporary files
*.log
*.tmp
*.swp

# Operating system metadata
.DS_Store
Thumbs.db
Desktop.ini

```


在模板基础上的技术栈适配说明：

Agent 创建 `.gitignore` 前，应检查项目中的 `package.json`、锁文件、语言配置、构建工具和部署方式，再补充对应规则。

例如：

- Node.js 项目可按需加入 `node_modules/`、`coverage/` 和实际构建目录。
- Python 项目可按需加入 `__pycache__/`、`.venv/`、`.pytest_cache/`。
- 桌面应用可加入安装包、签名产物和平台构建目录。
- 如果项目使用本地 `reference/` 保存不入库的讨论材料，可加入 `reference/`。

不要仅因为目录名常见就直接忽略 `dist/`、`build/`、`public/`、`assets/` 或 `data/`；应先确认这些目录是否需要进入版本控制或参与部署。

## .gitattributes 建议模板

这是一个通用固定模板：

```text
# Default: normalize detected text files to LF
* text=auto eol=lf

# Define an explicit binary-file attribute:
# do not normalize line endings, diff, or attempt text merges
[attr]binaryfile -text -diff -merge

# Documentation and configuration
*.md          text eol=lf
*.txt         text eol=lf
*.rst         text eol=lf
*.adoc        text eol=lf
*.json        text eol=lf
*.jsonc       text eol=lf
*.yaml        text eol=lf
*.yml         text eol=lf
*.toml        text eol=lf
*.xml         text eol=lf
*.ini         text eol=lf
*.properties  text eol=lf
*.csv         text eol=lf
*.tsv         text eol=lf
*.svg         text eol=lf

# Web source files
*.html        text eol=lf
*.htm         text eol=lf
*.css         text eol=lf
*.scss        text eol=lf
*.sass        text eol=lf
*.less        text eol=lf
*.js          text eol=lf
*.mjs         text eol=lf
*.cjs         text eol=lf
*.jsx         text eol=lf
*.ts          text eol=lf
*.tsx         text eol=lf
*.vue         text eol=lf
*.svelte      text eol=lf
*.astro       text eol=lf
*.graphql     text eol=lf
*.gql         text eol=lf

# Common programming languages
*.py          text eol=lf
*.rb          text eol=lf
*.php         text eol=lf
*.java        text eol=lf
*.kt          text eol=lf
*.kts         text eol=lf
*.go          text eol=lf
*.rs          text eol=lf
*.c           text eol=lf
*.h           text eol=lf
*.cc          text eol=lf
*.cpp         text eol=lf
*.hpp         text eol=lf
*.cs          text eol=lf
*.swift       text eol=lf
*.sql         text eol=lf

# Cross-platform scripts
*.sh          text eol=lf
*.bash        text eol=lf
*.zsh         text eol=lf
*.fish        text eol=lf
*.ps1         text eol=lf
*.psm1        text eol=lf
*.psd1        text eol=lf

# Windows-only batch scripts
*.bat         text eol=crlf
*.cmd         text eol=crlf

# Images
*.png         binaryfile
*.jpg         binaryfile
*.jpeg        binaryfile
*.gif         binaryfile
*.webp        binaryfile
*.avif        binaryfile
*.ico         binaryfile
*.bmp         binaryfile
*.tif         binaryfile
*.tiff        binaryfile
*.psd         binaryfile

# Audio and video
*.wav         binaryfile
*.mp3         binaryfile
*.ogg         binaryfile
*.opus        binaryfile
*.m4a         binaryfile
*.aac         binaryfile
*.flac        binaryfile
*.mp4         binaryfile
*.webm        binaryfile
*.mov         binaryfile

# Fonts
*.woff        binaryfile
*.woff2       binaryfile
*.ttf         binaryfile
*.otf         binaryfile
*.eot         binaryfile

# Compiled files, archives, installers, and other binary artifacts
*.wasm        binaryfile
*.pdf         binaryfile
*.zip         binaryfile
*.7z          binaryfile
*.rar         binaryfile
*.gz          binaryfile
*.bz2         binaryfile
*.xz          binaryfile
*.tar         binaryfile
*.exe         binaryfile
*.dll         binaryfile
*.so          binaryfile
*.dylib       binaryfile
*.msi         binaryfile
*.dmg         binaryfile
*.pkg         binaryfile
*.crx         binaryfile


```


## 操作仓库原则

### 仓库初始化检查

- 检查是否已初始化 Git。
- 检查现有 `.gitignore`、`.gitattributes`、远程仓库和 Git 状态。
- 已存在文件时合并规则，不直接覆盖。
- 不提交密钥、令牌、个人配置、未授权素材或默认不应追踪的本地构建产物。
- 若项目部署策略明确要求追踪构建产物，必须在项目的技术文档或 AGENTS.md 中说明允许提交的具体目录和原因。

### Git 操作安全边界

- 提交前检查 Git 状态和变更范围。
- 工作区存在无关改动时，不得默认使用 `git add -A` 或 `git add .`；应使用明确文件路径暂存本次需要提交的内容。
- 删除、覆盖、强制推送、重写历史、修改远程地址前必须明确确认。
- Push 前确认目标远程、分支和是否包含敏感信息。
- 首次推送空仓库时，先确认默认分支和远程仓库状态。

### 提交与发布

- 提交信息简洁描述实际改动。
- 提交前运行与改动相称的检查。
- 是否创建分支、PR 或直接推送，由项目规则和用户指令决定。
- Push、创建 PR、发布版本属于外部操作，必须获得明确授权。

> 当前版本：2026-07-27
> 维护原则：本文件是跨项目 Git 初始化与仓库操作规则的唯一来源。
