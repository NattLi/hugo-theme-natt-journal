# Moss Journal

基于 [Stack](https://github.com/CaiJimmy/hugo-theme-stack) 的 Hugo 随笔主题，提供宽幅首页、图片网格、导航、明暗配色和文章样式。文章、归档和搜索功能由 Stack 提供。

![Moss Journal 示例首页](https://raw.githubusercontent.com/NattLi/hugo-theme-natt-journal/main/images/screenshot.png)

主题原展示名为 Natt Journal，Hugo 模块地址保持原样。已发布的 v0.1.0 仍使用原展示名。

[路线图](ROADMAP.zh-CN.md) · [变更记录](CHANGELOG.zh-CN.md)

## 本地运行

需要 Hugo Extended 0.157.0 或更新版本、Go 和 Git。在主题目录运行。

已使用 Hugo Extended 0.157.0 和 0.158.0 完成发布前构建检查。详情见[验收记录](docs/release-readiness.zh-CN.md)。

```sh
hugo server --source exampleSite
```

示例站通过 `exampleSite/go.mod` 中的本地替换读取上一级主题。

## 安装

在站点目录初始化 Hugo 模块，并在 `hugo.toml` 导入主题。

```sh
hugo mod init example.org/my-blog
```

```toml
[[module.imports]]
  path = "github.com/NattLi/hugo-theme-natt-journal"
```

主题发布后可用 `hugo mod get github.com/NattLi/hugo-theme-natt-journal@v0.1.0` 固定版本。请提交站点的 `go.mod` 和 `go.sum`。

尚未发布时，也可以在已初始化模块的站点中引用本地主题目录。

```sh
go mod edit -require=github.com/NattLi/hugo-theme-natt-journal@v0.0.0
go mod edit "-replace=github.com/NattLi/hugo-theme-natt-journal=/主题的绝对路径"
hugo server
```

## 配置

```toml
[params]
  mainSections = ["post"]
  description = "记录见闻与想法。"

  [params.journal]
    subtitle = "记录见闻与想法。"
    avatar = "images/journal-mark.svg"
    imageRadius = 14

  [params.colorScheme]
    default = "auto"
    toggle = true

  [params.footer]
    since = 2024
    customText = "随笔与观察。"
```

在 `params.journal.colors` 和 `params.journal.darkColors` 中设置 `accent`、`ink`、`muted`、`line`、`accentInk`、`accentContrast`、`background` 和 `header`。`accentContrast` 控制强调色背景上的文字颜色。颜色使用六位十六进制值。完整默认值和导航配置见 [英文说明](README.md)。头像路径相对于站点的 `static/`，圆角单位为像素。

文章的 `image` 可指向页面资源、资源目录文件、静态文件或 HTTP 图片。无图文章使用占位图。将文章的 `featured` 设为 `true` 可在首页第一页突出显示该页中第一篇符合条件的文章。

页面资源和 `assets/` 中可处理的图片会生成响应式尺寸。静态文件使用原尺寸。需要图片说明时可设置 `imageAlt`。

首页的分类和标签可直接打开对应的分类页和标签页。相关文章按与当前文章的日期距离排序，匹配规则可通过站点的 `related` 配置调整。

归档页面使用 `layout = "archives"`。搜索页面使用 `layout = "search"`、`type = "page"` 和 `outputs = ["HTML", "JSON"]`。示例站包含这两个页面的配置。

站点可在 `assets/scss/custom.scss` 中先写 `@import "journal.scss";`，再添加自己的样式。英文和中文文案可通过站点的 `i18n/` 文件覆盖。

## 许可

主题采用 GPL-3.0-only。上游署名和修改记录见 [NOTICE.md](NOTICE.md)。

`images/` 中的预览使用 `exampleSite/` 的原创插图。署名说明见 [NOTICE.md](NOTICE.md)。
