# 个人 Fork 维护

`origin` 为 [eMUQI 的 Fork](https://github.com/eMUQI/nextai-translator)，`upstream` 为[官方仓库](https://github.com/nextai-translator/nextai-translator)。`main` 与上游同一提交，`personal` 集成日用补丁。写作动作的上游候选分支为 `feat/writing-action`，关联 [#1295](https://github.com/nextai-translator/nextai-translator/issues/1295)。

## 同步上游与管理补丁

在工作区干净时执行。若快进失败，先用 `git log --left-right --oneline main...upstream/main` 核对分叉来源。

```sh
git fetch upstream --prune
git fetch origin --prune
git switch main
git merge --ff-only upstream/main
git push origin main
git switch personal
git merge --no-edit main
```

在 personal 上运行下文的验证后，执行 `git push origin personal`。新功能用 `git switch --no-track -c feat/<name> upstream/main` 创建，完成验证后推送到 origin，再通过 `git merge --no-ff feat/<name>` 集成到 personal。向上游提交时选官方 main 为 base，个人 Fork 的独立功能分支为 head，先用 `git diff upstream/main...feat/<name>` 核对范围。

上游接受补丁后，先同步 main 并合入 personal。普通合并可用 `git branch --merged upstream/main` 检查。若上游 squash 或重写了实现，核对上游合并提交、`git diff upstream/main...personal` 和行为测试，解决差异时保留已接受的上游实现。后续集成不再挑取该补丁，验收完成后归档对应功能分支。直接 revert 旧补丁可能连同已进入上游的功能一起撤销。

## 日常验证和本地构建

`package.json` 固定 pnpm 9.1.3，锁文件为 v9。上游 CI 使用 Node 18，桌面打包工作流固定 Rust 1.99.1。在 Windows 准备 MSVC Build Tools、Windows SDK、WebView2，在 macOS 准备 Xcode Command Line Tools。运行桌面包使用的 Tauri CLI 来自项目依赖。

```sh
pnpm install --frozen-lockfile
pnpm lint
pnpm exec vitest run
export PLAYWRIGHT_BROWSERS_PATH="$PWD/node_modules/.cache/ms-playwright"
pnpm exec playwright install chromium
pnpm exec vite build -c vite.config.chromium.ts
pnpm test:e2e
pnpm build-tauri-renderer
pnpm exec tauri build --no-bundle
```

渲染器产物在 `dist/tauri/`。最后一条命令生成 release 可执行文件，可用于本机试用。安装包另行打包。Playwright 覆盖 Chromium 扩展，系统快捷键、悬浮窗和向其他应用回填需要桌面验收。

## 保留配置与更新设置

个人单机版沿用 [Tauri 配置](../src-tauri/tauri.conf.json)中的 `NextAI Translator` 和 `xyz.yetone.apps.openai-translator`。两个版本共用用户数据和全局快捷键。切换版本前从托盘彻底退出应用，保留旧安装包，并在私有位置备份以下目录。备份中可能含有 API 密钥和 WebDAV 凭据。

| 平台 | 设置和本机数据 | WebView 数据 |
| --- | --- | --- |
| Windows | `%APPDATA%\xyz.yetone.apps.openai-translator\`，包含 `config.json` | `%LOCALAPPDATA%\xyz.yetone.apps.openai-translator\`，包含 WebView2 的 `EBWebView` |
| macOS | `~/Library/Application Support/xyz.yetone.apps.openai-translator/`，包含 `config.json` | 常规非沙盒安装的 `~/Library/WebKit/xyz.yetone.apps.openai-translator/` |

若旧版仍保留同级 `xyz.yetone.apps.nextai-translator` 配置目录，也一并备份。安装后核对提供商、快捷键、自定义动作、历史及生词本。后几项使用本机 IndexedDB，WebDAV 同步范围见[设置同步说明](webdav-settings-sync.md)。需要还原时，先退出个人版并单独备份其新数据，再恢复对应版本和备份目录。

内置更新器使用官方 `latest.json` 和官方公钥。日用个人版可在设置中关闭自动检查，并通过个人构建更换版本。从托盘手动检查并安装官方更新会切回官方版本。公开分发和独立更新通道应另外确定版本策略、自己的更新签名密钥、Windows 代码签名及 macOS Developer ID 签名与公证。

## 个人 GitHub Actions 打包

[个人构建工作流](../.github/workflows/test-build.yaml) 在 `personal` 有代码变更时运行，也可以手动为该分支构建。三个任务分别生成 Windows x64 NSIS 安装包、Apple Silicon DMG 和 Intel Mac DMG。每个 artifact 的名称含有目标架构和完整提交号。GitHub 保留产物 30 天，登录且有仓库读取权限的用户可以下载。[GitHub 下载说明](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts)

```sh
gh workflow run test-build.yaml --repo eMUQI/nextai-translator --ref personal
gh run list --repo eMUQI/nextai-translator --branch personal --workflow test-build.yaml
gh run download <run-id> --repo eMUQI/nextai-translator --dir ./release/<run-id>
```

工作流使用只读仓库权限。安装器版本取自最近的上游发布标签（例如 `v0.6.87`），多个个人构建可用 artifact 名中的提交号区分。Tauri 的临时打包配置关闭本次更新签名产物生成。构建使用上游应用标识和更新地址，Windows 安装包没有个人代码签名，macOS 安装包没有 Developer ID 签名和公证。用官方签名安装包覆盖个人版本前，先备份配置。

[Release](../.github/workflows/release.yaml) 会创建并公开 Release，[WinGet](../.github/workflows/winget.yml) 针对官方软件包标识。日用构建使用上面的分支和工作流，版本标签留给上游。

## 写作快捷键的桌面验收

记录操作系统、安装包提交号、提供商、宿主应用和实测结果。以下均为待执行项。

- [ ] 使用含旧设置的配置启动，确认写作动作为翻译。选择目标语言，在其他应用的输入框选中一句话并触发原写作快捷键，检查仅选区被翻译及状态提示。
- [ ] 在设置中保存润色。确认目标语言控件隐藏或禁用，立即在同一输入框用快捷键润色“嗯，我我觉得这个事情明天再说吧”。核对中文输出、原意、周围文字及润色状态提示。
- [ ] 在目标语言原为中文时，润色 “I I think we should, um, send it tomorrow.”。确认仍输出英文。在多行文本框测试换行、逐段回填及结束后悬浮窗消失。
- [ ] 在未选中文字时测试整个输入框。交替切换两个动作并保存，确认每次按键采用刚保存的动作；切回翻译时原目标语言仍在。退出并重启后复测。
- [ ] 用空白输入和可控的提供商错误分别触发；在可中止请求的测试提供商中途终止一次。恢复服务后立即再次按键，核对无旧内容插入、无双重任务、可继续写作。使用临时文本进行此项测试。
- [ ] 验证主窗口原有翻译/润色、浏览器扩展的翻译及设置。若使用 WebDAV，用单独的测试目录在两端同步写作动作，确认目标语言设置仍保留。

PR 草案应说明桌面行为和平台覆盖，注明已运行的验证命令，附不含隐私内容的设置截图或 GIF，在正文写 `Refs #1295`。
