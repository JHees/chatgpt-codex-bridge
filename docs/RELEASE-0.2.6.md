# Codex App Chat Bridge 0.2.6

修复 Windows 版 Codex 26.1209.5187.0 更新后，Bridge 显示 `APP_UNSUPPORTED` 且模型列表为空的问题。

## 修复

Bridge 现在能从新版应用中找到原生 Chat 服务，恢复后台连接和模型选择。若检测到多个不同的服务实例，Bridge 会暂停连接，避免选错实例。

通过 Codex Script Loader 更新，或使用配套的 `.sha256` 文件校验 `bridge-0.2.6.zip` 后安装完整插件包。随包的 `bridge-chat` 技能由 Loader 管理。输入区入口仍需当前任务提供兼容的 Codex 编辑器。

## English

This release fixes an empty model list and the `APP_UNSUPPORTED` error after updating to Codex Desktop for Windows 26.1209.5187.0.

Bridge now finds the native Chat service in the updated app, restoring the background connection and model picker. If multiple distinct service instances match, Bridge pauses the connection to avoid selecting the wrong one.

Update through Codex Script Loader, or verify `bridge-0.2.6.zip` against its `.sha256` file and install the complete package. Loader manages the bundled `bridge-chat` skill. The composer control still requires a compatible Codex task editor.

[Full Changelog](https://github.com/JHees/chatgpt-codex-bridge/compare/v0.2.5...v0.2.6)
