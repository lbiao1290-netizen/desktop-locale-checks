# Codex 桌面端中文设置兼容测试

[macOS 15 和 Windows](https://github.com/lbiao1290-netizen/desktop-locale-checks/actions/workflows/check.yml) · [macOS 26](https://github.com/lbiao1290-netizen/desktop-locale-checks/actions/workflows/mac26.yml)

这个仓库单独测试 Codex 内置简体中文的启用与还原。测试使用临时目录和示例配置，不登录模型服务，不修改下载的客户端，不上传构建产物。

| 测试环境 | 检查内容 |
| --- | --- |
| macOS 15 和 26 · Apple Silicon 和 Intel | 系统架构、配置写入与还原、官方应用签名、版本及可执行文件架构 |
| Windows 11 ARM64 和 Windows Server 2025 x64 | 架构识别、原生工具编译、配置保护、MSIX 签名及资源摘要 |

原生 Mac 文件测试使用模拟的客户端信息，下载的官方应用单独做签名检查。测试通过仅说明列出的项目符合预期，不能证明整套界面已经翻译，也未覆盖真实用户登录、系统安全提示和应用升级后的全部行为。

## 核对源码

`desktop-locale-checks.zip.b64` 是用 Base64 编码的独立源码归档。下载仓库后，在装有 Node.js 的电脑上，从仓库根目录执行以下命令即可还原 ZIP 并打印 SHA-256。

```sh
node -e "const fs = require('fs'), b = Buffer.from(fs.readFileSync('desktop-locale-checks.zip.b64','utf8'),'base64'); console.log(require('crypto').createHash('sha256').update(b).digest('hex')); fs.writeFileSync('desktop-locale-checks.zip', b, {flag:'wx'})"
```

预期 SHA-256 为 `f4438dc8dacaae75d6af41c61a11edfe619fdfc2d9f1f7fe750702c8ecbdd539`。解压后可检查 `tools/codex-locale` 中的源文件和第三方许可，以及 `qa` 目录中的测试脚本。运行 `node test-locale.mjs` 可离线检查配置的启用与还原。

## 在 GitHub 上测试

维护者可在 Actions 内手动运行 Desktop locale checks 或 macOS 26 locale checks。工作流只使用公开仓库的标准运行器，设置只读权限，每个任务最多 12 分钟。需要联网下载厂商安装包和编译依赖。客户端更新可能造成版本或摘要不匹配，请重新核对后再发布。
