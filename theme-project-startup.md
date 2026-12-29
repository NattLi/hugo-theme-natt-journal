# Natt Journal 主题项目启动文档

本页保留项目启动时的设计与迁移计划。当前安装方式、进度和变更请参阅 [使用说明](README.zh-CN.md)、[路线图](ROADMAP.zh-CN.md)及[变更记录](CHANGELOG.zh-CN.md)。

## 项目目标

把 Natt Blog 的 2.2 设计整理成可供其他 Hugo 博客安装的主题。主题基于 Stack，保留 Stack 的文章、归档、搜索等能力，提供自己的首页、导航、配色和图片布局。

建议仓库名为 `hugo-theme-natt-journal`。本文用 `github.com/NattLi/hugo-theme-natt-journal` 演示，创建仓库后请统一替换为实际地址。

本文件可直接复制到新仓库。当前博客继续独立维护，新主题成熟后再评估让博客通过模块引用它。

## 技术路线

使用 Hugo Modules 引入 Stack，并在主题中覆盖需要调整的模板和样式。Hugo 会优先读取站点文件，再读取主题组件，同路径的主题文件按导入顺序查找。

Stack 的模块路径为 `github.com/CaiJimmy/hugo-theme-stack/v4`。当前博客的 Stack 子模块固定在提交 `03bf8b0c3febf737fd4c7de39f402cb64a65e332`，建议从这个版本开始，升级 Stack 时单独检查兼容性。

主题仓库需要 Hugo Extended、Go 和 Git。SCSS 编译需要 Extended。最低 Hugo 版本应以实际构建和依赖要求为准。

## 建立仓库

在 GitHub 创建空仓库后，将它克隆到本地。进入新仓库，初始化 Hugo 模块。

```sh
hugo mod init github.com/NattLi/hugo-theme-natt-journal
```

在主题根目录创建 `hugo.toml`，导入 Stack。

```toml
[[module.imports]]
  path = "github.com/CaiJimmy/hugo-theme-stack/v4"
```

解析并固定依赖。以下提交与当前博客使用的 Stack 版本一致。

```sh
hugo mod get github.com/CaiJimmy/hugo-theme-stack/v4@03bf8b0c3febf737fd4c7de39f402cb64a65e332
```

提交生成的 `go.mod` 和 `go.sum`。如果采用其他 Stack 版本，记录实际版本及原因。

建议目录如下。

```text
hugo-theme-natt-journal/
├── hugo.toml
├── go.mod
├── go.sum
├── theme.toml
├── LICENSE
├── README.md
├── layouts/
│   ├── baseof.html
│   ├── home.html
│   └── _partials/
├── assets/scss/custom.scss
├── static/
├── exampleSite/
│   ├── hugo.toml
│   └── content/
└── images/
    ├── screenshot.png
    └── tn.png
```

这是建议结构。Stack 提供的模板、脚本和样式通过模块继承使用，按需覆盖。

## 从现有博客迁移

源仓库为 [natt_blog_hugo](https://github.com/NattLi/natt_blog_hugo)。从已发布的 2.2 版本开始整理。

| 博客中的文件 | 主题中的用途 |
| --- | --- |
| `layouts/baseof.html`、`layouts/_partials/site-header.html` | 页面框架和导航 |
| `layouts/home.html`、`layouts/_partials/journal/` | 首页、图片卡片、分类和标签 |
| `layouts/_partials/footer/footer.html` | 页脚和 Stack 署名 |
| `layouts/_partials/article/components/related-content.html` | 相关文章排序和展示 |
| `layouts/_default/search.html` | 搜索页，依赖 Stack 的搜索脚本与输出配置 |
| `layouts/_partials/helper/image.html` | 图片资源处理，检查与 Stack 同名文件的差异 |
| `assets/scss/custom.scss` | 配色、圆角、响应式网格和文章样式 |

迁移时保留原有目录层级，逐项确认 Stack 的模板和样式依赖。Stack 的 `assets/scss/style.scss` 会导入 `custom.scss`，当前样式也使用了 Stack 的 SCSS 混入。主题和使用者都可以提供同路径的 `custom.scss`，站点文件会覆盖主题文件。可将主要样式移到带主题名称的 SCSS 文件，再由主题的 `custom.scss` 导入，并在文档中说明站点覆盖方式。

## 去掉博客专属设置

- 将首页标题、简介、头像、导航和页脚内容改为从站点配置读取。当前导航头像写死为 `images/eimi-nattblog-full.jpg`，应改为可配置路径，并准备有使用权的默认图标。
- 为配色和图片圆角提供主题参数。建议保留当前亮绿 `#BBEC55` 和 `14px` 圆角作为默认值，同时保留深色模式。
- 将中文固定文案移到 Hugo 的 `i18n/` 翻译文件，提供默认语言和中文翻译。
- 检查搜索所需的 JSON 输出和 Stack 的脚本资源，记录使用者需要的配置。
- 不迁移博客的私人文章、个人照片、站点域名、统计代码和账号配置。当前 `layouts/partials/head/custom.html` 含博客的 Google Analytics 标识，不应复制到主题。
- 检查图片和字体的授权。示例站使用自制或有明确再分发许可的素材。

## 示例站与本地开发

在 `exampleSite/` 放置少量示例文章、分类、标签和 About 页面，覆盖有封面和无封面的情况。示例配置使用 `https://example.com/`，并配置首页、归档、搜索和关于页面的菜单。

本地开发时，可让示例站通过 Go 模块的本地替换读取主题。先在 `exampleSite/hugo.toml` 中写入站点配置，并加入以下导入。

```toml
baseURL = "https://example.com/"
title = "Journal Demo"

[[module.imports]]
  path = "github.com/NattLi/hugo-theme-natt-journal"
```

在 `exampleSite` 目录运行以下命令，路径需与实际仓库模块名一致。

```sh
hugo mod init example.com/journal-demo
go mod edit -require=github.com/NattLi/hugo-theme-natt-journal@v0.0.0 -replace=github.com/NattLi/hugo-theme-natt-journal=..
hugo server
```

本地替换仅用于从完整主题仓库运行示例。发布后，其他站点可在自己的配置中导入主题模块，并通过 `hugo mod get github.com/NattLi/hugo-theme-natt-journal@v0.1.0` 固定已发布版本。使用前应先初始化站点的 Hugo 模块。

示例站还需要补齐搜索页的 JSON 输出、归档和搜索内容文件。可参考现有博客的 `hugo.toml`、`content/archives/` 和 `content/search/`，移除个人信息后使用。

## 署名和许可

Stack 的 `theme.toml` 标注 GPL-3.0-only，原仓库 README 请求保留 “Theme Stack designed by Jimmy” 及链接。主题应保留上游许可证、版权和署名声明，页脚也保留 Stack 与作者链接。记录基于 Stack 的修改和相关日期。

分发基于 Stack 的衍生代码时，应遵守 GPL 的许可和源代码提供要求。不要直接把整体代码改标为 MIT。示例内容和图片应分别确认授权。具体条款见 [Stack 许可证](https://github.com/CaiJimmy/hugo-theme-stack/blob/master/LICENSE)与 [Stack README](https://github.com/CaiJimmy/hugo-theme-stack#copyright)。

在 `theme.toml` 填写主题名称、GPL 许可、仓库地址、功能、标签、支持的 Hugo 版本和作者信息，并按需填写 `[original]` 中的 Stack 作者和仓库信息。

## 发布前检查

- 使用示例站运行 Hugo，检查首页、文章、About、归档、搜索和分页链接。
- 检查桌面和手机布局、深色模式、无封面文章、长标题、图片圆角和相关文章。
- 用新的空白 Hugo 站点按 README 安装，确认主题与 Stack 依赖能正常加载。
- 在 README 写明安装步骤、配置参数、最低 Hugo 版本、Stack 依赖和署名。
- 创建主题版本标签，例如 `v0.1.0`，并记录变更。
- 为主题目录准备 3:2 的截图和缩略图。Hugo 官方目录要求截图至少 1500×1000，缩略图至少 900×600。

## 提交 Hugo 官方目录

如果希望进入 [Hugo Themes](https://themes.gohugo.io/)，先按 [hugoThemesSiteBuilder 的说明](https://github.com/gohugoio/hugoThemesSiteBuilder)准备 `theme.toml`、`hugo.toml`、README 和截图。官方要求派生主题有明显区别，请在 README 说明首页布局、图片呈现、配色和导航等设计变化。

随后 fork 官方目录仓库，在 `themes.txt` 按字母顺序加入主题地址，提交 PR 并查看预览构建结果。具体流程以官方仓库当时的说明为准。

## 参考

- [Hugo 主题组件](https://gohugo.io/hugo-modules/theme-components/)
- [Hugo Modules 使用说明](https://gohugo.io/hugo-modules/use-modules/)
- [Stack 源仓库](https://github.com/CaiJimmy/hugo-theme-stack)
