# QuickTranslate

QuickTranslate is a Tauri 2 desktop app for Chinese ↔ English translation. It sends the text you enter to a configured OpenAI-compatible chat-completions provider. The browser preview only shows the React interface.

[English](#quicktranslate) · [简体中文](#简体中文)

[![最近提交](https://img.shields.io/github/last-commit/shengdabai/QuickTranslate)](https://github.com/shengdabai/QuickTranslate/commits)
[![Star 数](https://img.shields.io/github/stars/shengdabai/QuickTranslate?style=social)](https://github.com/shengdabai/QuickTranslate/stargazers)
[![关注 @shengdabai](https://img.shields.io/github/followers/shengdabai?style=social)](https://github.com/shengdabai)

## Build and check the interface

Use [Node.js](https://nodejs.org/) 22.12 or later on the 22.x line to match the [Node 22 CI](.github/workflows/build.yml).

```sh
git clone https://github.com/shengdabai/QuickTranslate.git
cd QuickTranslate
npm ci
npm run check:tauri
npm test
npm run build
npm run dev -- --host 127.0.0.1
```

Open `http://127.0.0.1:1420/`. Use the preview to inspect the layout without API keys or a desktop build. A normal browser cannot use the native settings, credential, translation, tray or global shortcut functions. The build writes web files to `dist/`, not a desktop installer. `check:tauri` checks installed npm packages against the Rust lockfile. The tests cover repository scripts and settings behavior without using a real key, provider or clipboard.

## Run the native desktop app

Build from source using the steps below. The [GitHub build workflow](.github/workflows/build.yml) checks the web build and runs `cargo check --locked` on Linux. It does not build or upload a desktop installer.

The desktop path also needs [Rust](https://www.rust-lang.org/tools/install) 1.90 or later, [pnpm](https://pnpm.io/installation) on PATH, and the [Tauri platform prerequisites](https://v2.tauri.app/start/prerequisites/). Stop the standalone Vite preview first so port 1420 is available. After installing the locked frontend dependencies, run from the repo root:

```sh
npm run tauri -- dev
```

The app starts hidden in the system tray. Click the tray icon or press `⌘⇧T` on macOS or `Ctrl+Shift+T` on other desktop platforms. Open Settings, enter a provider key and save. Press `⌘Enter` or `Ctrl+Enter` in the input, or click the translate button. To build a desktop bundle on your current platform, use `npm run tauri -- build`. Bundle output is under `src-tauri/target/release/bundle/`. A web build or CI Rust check does not verify a bundle, desktop shortcut or real translation.

## Data and access

- The Rust backend sends the entered text and bearer key to the configured provider. With the URL and model fields empty, it uses DashScope with `qwen-turbo`. A compatible local server can be used with a nonempty key.
- Set the provider base URL, without `/chat/completions`. Remote URLs must use HTTPS. Loopback may use HTTP. URLs with embedded credentials, query parameters or fragments are rejected. The backend does not follow redirects.
- The URL and model are saved in the local settings store. The API key goes through the native credential commands rather than the frontend settings store. Only use providers you trust with the text and key. Do not put either in issues or screenshots.
- The app does not monitor your clipboard. It writes the result only if you click Copy. Manual pasting is separate.

## Repository map

| Path | Purpose |
| --- | --- |
| [src/components/](src/components/) | Translation and settings interface |
| [src/settings.ts](src/settings.ts) | Settings read and write order |
| [src-tauri/src/translate.rs](src-tauri/src/translate.rs) | Request construction and response handling |
| [src-tauri/tauri.conf.json](src-tauri/tauri.conf.json) | Native window, frontend hooks and bundle settings |
| [scripts/](scripts/) | Local version checks and script tests |
| [SECURITY.md](SECURITY.md) | Private reporting guidance |

## 简体中文

QuickTranslate 是一个常驻托盘、置顶的中英翻译桌面工具。它不是浏览器扩展。只看界面时，按上方命令锁定安装依赖并启动回环 Vite，打开 `http://127.0.0.1:1420/` 即可。浏览器不具备原生设置、翻译、托盘或全局快捷键功能。

实际使用请安装 Rust、pnpm 和 Tauri 平台依赖，停止单独运行的 Vite，再执行 `npm run tauri -- dev`。初始窗口隐藏，点击托盘或按 macOS 的 `⌘⇧T`、其他桌面平台的 `Ctrl+Shift+T` 呼出。设置中输入密钥并保存，再输入内容并点击翻译。可用 `⌘Enter` 或 `Ctrl+Enter` 提交。只有点击复制才会把译文写到剪贴板。

提交时，原文和密钥会发送到配置的模型服务。默认使用 DashScope 和 `qwen-turbo`。远程地址须用 HTTPS，本机回环地址可用 HTTP，且不要在地址中写入账号密码、查询参数或片段。地址和模型写入本机设置，密钥由原生凭据命令处理。不要用真实密钥或敏感原文测试网页预览。

`npm test` 只覆盖仓内脚本和设置替身，`npm run build` 只生成网页文件。GitHub 构建流程在 Linux 上运行 `cargo check --locked`，不生成或上传桌面安装包。要生成安装包，请在目标平台从源码运行 `npm run tauri -- build`。打包通过不代表已经验证桌面运行、真实翻译或快捷键。

## Maintainer and license

Built by **Tony (Sheng)**. [Follow @shengdabai](https://github.com/shengdabai).

Related projects: [VoiceReaderApp](https://github.com/shengdabai/VoiceReaderApp), [LinguaLens](https://github.com/shengdabai/LinguaLens), and [chinese-learning-app](https://github.com/shengdabai/chinese-learning-app).

Released under the [MIT License](LICENSE).
