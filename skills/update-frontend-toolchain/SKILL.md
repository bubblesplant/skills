---
name: update-frontend-toolchain
description: 更新或检查本机前端工具链。用 vp upgrade 更新全局 Vite+ CLI，从 npm 查询 pnpm 最新稳定版后用 mise 升级，并在验证后卸载可清理的旧版 pnpm。适用于全局工具维护。
---

# Update Frontend Toolchain

用户要求更新前端工具链时，处理全局 `vp` 和 mise 管理的全局 `pnpm`。用户只指定一个工具时，执行相应步骤。优先在用户主目录等无项目级版本约束的目录运行，避免项目的 mise 配置、`packageManager` 或 `devEngines.packageManager` 影响全局验证。

## Vite+

执行 `vp --version` 记录全局 CLI 版本，运行 `vp upgrade`，完成后再次核对 `vp --version` 的首行。仅检查更新时用 `vp upgrade --check`。`vp upgrade` 的作用范围是全局 CLI。 [Vite+ 升级文档](https://viteplus.dev/guide/upgrade)

## pnpm

Windows PowerShell 中的 `mise` 函数可能吞掉参数分隔符 `--`。以下 `mise exec` 命令在这种环境中统一使用 `mise.exe exec`。

1. **查询目标。** 默认查询 npm 官方源的 `latest` 标签，取 JSON 字符串中的精确稳定版。PowerShell 可直接读取 `(Invoke-RestMethod https://registry.npmjs.org/pnpm/latest).version`。查询失败或结果不是稳定版时，先解决版本来源问题再升级。用户指定版本或发布渠道时按其要求选择目标。

   ```sh
   npm view pnpm@latest version --json --registry=https://registry.npmjs.org
   ```

2. **记录当前状态。** 用 `mise ls pnpm --global --current --json` 和 `mise ls pnpm --installed --json` 确认全局选择、配置来源及已安装版本。仅查询时到此为止。全局已选中目标版本时直接验证。当前版本高于目标时，只有用户要求切换到该目标才执行降级。
3. **安装并切换。** 将命令中的 `<版本>` 替换为已确认的精确版本。依次执行 `mise install pnpm@<版本>` 和 `mise exec pnpm@<版本> -- pnpm --version`，确认候选版可用后执行 `mise use --global --pin pnpm@<版本>`。 [mise use](https://mise.jdx.dev/cli/use.html)
4. **验证生效。** 在相同的无项目约束目录运行 `mise which pnpm`、`mise exec -- pnpm --version` 和 `pnpm --version`。两条版本命令都应返回目标，终端应解析到 mise 的安装目录或 shim。若发现 PATH 冲突或旧路径，用 `Get-Command pnpm -All`（Windows）或 `command -v pnpm`（POSIX）定位来源，刷新 mise 激活或打开新终端再核对。验证失败时保留旧版。若 mise 已选中新版且新版无法运行，恢复原先可用的全局版本并复检。
5. **卸载旧版。** 验证通过后，用 `mise ls pnpm --installed --prunable --json` 列出可清理候选。只选版本号低于目标且已确认无需继续使用的 mise 安装项。用 `mise ls pnpm --all-sources` 和已知项目的版本约束核对是否仍有引用。逐个执行 `mise uninstall pnpm@<精确旧版本>`，随后复查已安装列表和 `pnpm --version`。 [mise uninstall](https://mise.jdx.dev/cli/uninstall.html)

分别报告 `vp` 和 `pnpm` 的升级前后版本、验证结果、已卸载的版本及保留原因。两个工具可独立完成，按各自实际结果汇报。
