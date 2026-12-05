# Friday

这里是 Friday 的公开发布仓库，只提供构建产物、校验文件和发布说明，不存放产品源码。

## 下载

前往 [GitHub Releases](https://github.com/TAOMA-06/friday/releases) 下载与你的平台匹配的安装包。当前提供 [macOS Apple Silicon 预发布版](https://github.com/TAOMA-06/friday/releases/tag/v0.1.0-preview.5aa7826)。它来自旧版 Friday 基线，未通过 macOS 签名验证和 Gatekeeper 检查，不是正式安装包。

将 DMG 和同名的 `.sha256` 文件下载到同一个目录，再运行：

```sh
shasum -a 256 -c Friday-0.1.0-5aa7826-macos-arm64.dmg.sha256
```

## 开发与发布

Friday 的开发、测试和构建由 Friday-home 及组件仓的现有工作流负责。这个仓库不跟踪任何源码分支，也不在这里构建产品。请下载 Releases 中的附件；GitHub 自动生成的 `Source code` 压缩包只包含本发布仓的文件，不是 Friday 产品源码。
