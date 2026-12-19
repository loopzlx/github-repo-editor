# GitHub 仓库编辑器 · Token 直连

一个**单文件、零后端**的网页工具：在浏览器里输入 GitHub Personal Access Token，直接读写你的仓库文件。所有请求只发往 `api.github.com`，不经过任何第三方服务器。

> 打开即用：下载 `index.html`，用浏览器打开即可；也可以直接部署到 GitHub Pages。

## 功能

| 模块 | 能力 |
| --- | --- |
| 认证 | 粘贴 PAT（`ghp_…` 或细粒度 `github_pat_…`），自动校验并显示账号 |
| 仓库 | 手填 `owner/repo`，或粘贴仓库网址自动解析；也可从最近更新的 100 个仓库中点选 |
| 分支 | 自动拉取分支列表，下拉切换，文件树随之刷新 |
| 文件树 | 递归树一次拉全量，目录折叠、按名筛选（`Ctrl+K`）、显示大小；仓库过大被 GitHub 截断时给出提示 |
| 读取 | Contents API + Base64 解码（正确处理中文 / UTF-8）；超过 1 MB 自动改用 Blobs API |
| 写入 | 改内容 → 填提交说明 → 「保存并提交」，`PUT /contents` 自动带原 sha；SHA 冲突（409）可确认后覆盖重试 |
| 重命名 / 移动 | 直接改路径输入框再保存，走 Git Trees API 一次提交完成「新增 + 删除」，历史连续保留 |
| 批量提交 | 「暂存」把多个文件的改动攒在本页，一次 commit 全部写入仓库 |
| 删除 | `DELETE /contents` 带 sha，生成一次提交，可从历史找回 |
| 图片 | png / jpg / gif / webp / svg 等自动显示只读预览；可从本机上传图片（base64 直传），Markdown 中自动插入引用 |
| 下载 | 编辑区右上角下载当前文件源码；「⋯ → 下载仓库源码（ZIP）」会先 HEAD 探测 `gh-proxy.com` 镜像，约 4 秒无响应自动回落官方 `codeload.github.com` 直链；也可手动「强制走镜像」。私有仓库带不了 token 走镜像，改为浏览器内逐个拉 blob 自写 zip |
| 草稿保护 | 编辑停顿 0.7 秒即写入本机 localStorage；重开同一文件时提示「恢复 / 丢弃」 |
| 提交记录 | 最近 30 条时间线，点「改动」展开按文件分组的 `+/−` 彩色 diff |
| Issues | 只读列出打开的 Issue（过滤 PR），标签按仓库颜色渲染 |
| Markdown | `.md` 支持预览（标题 / 列表 / 表格 / 代码块 / 引用 / 链接 / 图片） |
| 界面 | 极简单色 hairline 风格、深浅主题、可拖拽侧栏、字号调节、行号与字数统计、手机端自适应 |

## 使用方法

1. GitHub → **Settings → Developer settings → Personal access tokens**
2. 细粒度 token 勾选目标仓库的 **Contents: Read and write**；要读提交与 Issue 再加 **Metadata: Read**
3. 粘贴 token、填 `owner` / `repo`，点「连接」
4. 左侧点文件读取，改完后填提交说明，点「保存并提交」

## 快捷键

- `Ctrl/⌘ + S` 保存并提交
- `Ctrl + K` 聚焦文件搜索
- `Tab` 插入两个空格
- 侧栏右边缘可拖拽调宽

## 安全说明

- Token 只存在于页面内存中，只发往 `api.github.com`
- 勾选「记住 Token」才会写入本机 `localStorage`，公共电脑请勿勾选
- 用完可在 GitHub 上撤销该 token
- 建议使用**细粒度 token**并只授权需要的仓库，不要用带 `delete_repo` 等管理权限的全权限 token

## 限流友好

- 写请求（POST/PUT/PATCH/DELETE）之间自动保留约 0.4 秒间隔，避免触发「内容创建」二级限流（约 80 次/分钟、500 次/小时）
- 遇到 `429` 或 403 二级限流会指数退避自动重试，最多 3 次，优先遵循响应里的 `Retry-After`
- 批量改文件建议用「暂存 → 一次提交」，N 个文件只算 1 次内容创建请求

## 限制

- 二进制文件只能预览 / 上传，不能在线文本编辑
- 带 token 的请求限流为 5000 次/小时
- 不支持新建分支、提 PR；删除没有回收站（但可从提交历史恢复）
- 单文件超过 100 MB 会被 GitHub 拒绝

## License

MIT
