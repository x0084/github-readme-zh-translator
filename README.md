# 中文翻译 · GitHub 项目 README 翻译器

把别人开源项目的 GitHub README 翻译成简体中文，方便快速看懂项目是干什么的、怎么安装、怎么使用。

## 功能

- 输入 GitHub 仓库链接，或 `owner/repo`，自动读取公开仓库的 README
- 逐段翻译成简体中文
- 尽量保留代码块、行内代码、命令、链接和图片
- 中文译稿、双语对照、原文三种视图
- 复制或下载中文 Markdown
- 最近翻译保存在浏览器本地
- 没有 README 时，可以粘贴文档、Issue 或说明文字翻译
- 可选 MyMemory 免费接口，或自建 LibreTranslate 接口

## 使用方法

直接用浏览器打开 `index.html` 即可，不需要安装依赖。

也可以把仓库开启 GitHub Pages：

1. 进入仓库的 **Settings**
2. 打开 **Pages**
3. Source 选择 **Deploy from a branch**
4. Branch 选择 `main`，目录选择 `/ (root)`
5. 保存后等待 GitHub 生成访问地址

## 翻译服务说明

默认使用 MyMemory 免费接口。它有每日额度限制；在页面设置中填写邮箱可以提高免费额度，邮箱只保存在浏览器本地，并随翻译请求发送给 MyMemory。

长期或大量使用时，建议自建 [LibreTranslate](https://github.com/LibreTranslate/LibreTranslate)，然后在页面设置中切换到 LibreTranslate，填写自己的服务地址和 API Key。

## 注意事项

- 目前只读取公开仓库的 README
- 机器翻译可能误译术语，执行命令、修改配置前请对照原文
- GitHub 未登录 API 和免费翻译接口都有请求额度限制

## 技术实现

- 原生 HTML、CSS、JavaScript，无构建步骤
- GitHub REST API 读取仓库信息和 README
- Markdown 分块后逐段翻译，代码与链接先占位保护、译后再还原
- Marked 渲染 Markdown，DOMPurify 清理 HTML
- localStorage 保存设置和最近翻译
