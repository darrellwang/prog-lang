# prog-lang 项目长期记忆

## 项目概况
- 仓库 `prog-lang`：多语言（Java/C#/Python/Go）技术对比文档集，含 `.htm` 对比页与 `.md` 指南。
- GitHub 远程：`https://github.com/darrellwang/prog-lang`，分支 `main`。
- Git user: Darrell Wang <hgwql@163.com>。

## Markdown → PDF（中文）工具链
- 环境：pandoc 3.1.3、xelatex、node v24、python3.12。
- **推荐方案：pandoc + weasyprint**（HTML 路线，中文友好、快）。
  - weasyprint 装在 venv：`~/.cache/weasyprint-venv`（系统 Python 受 PEP 668 限制，勿直接 pip）。
  - 字体：正文 `Noto Sans SC`，代码 `Noto Sans Mono CJK SC`（均含 CJK，系统已装）。
  - 命令模板：
    `pandoc <in.md> -o <out.pdf> --pdf-engine=~/.cache/weasyprint-venv/bin/weasyprint --css=<style.css> --toc --toc-depth=2 --highlight-style=tango -V lang=zh-CN`
- **xelatex 路线慎用**：CJK 字体路由易报 `Invalid font: -1`；且出错时子进程不随 `timeout` 退出，会挂死至工具超时。
- 自定义 CSS 要点：`@page{size:A4;margin}` + `@bottom-center{content:counter(page)}` 加页码；`pre{white-space:pre-wrap;word-break:break-word}` 防代码溢出；`nav#TOC` 样式化目录。

## Git 远程凭证（安全注意）
- `remote.origin.url` 当前嵌入了 GitHub PAT（明文存于本仓库 `.git/config`）。非独占环境应改回 `https://github.com/darrellwang/prog-lang` 并用 credential helper 或 SSH。
