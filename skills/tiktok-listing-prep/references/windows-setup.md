# Windows 安装与换机

## 安装 Node.js 和紫鸟 CLI

1. 在 Node.js 下载页选 **LTS → Windows → x64 → Windows Installer (.msi)**。ARM64 电脑选 ARM64。双击安装包，保留 `npm package manager` 和 `Add to PATH`。完成后重开 PowerShell。 [Node.js 官方下载](https://nodejs.org/en/download/)
2. 在运行影刀的同一个 Windows 用户下检查 Node.js 和 npm。尚未安装紫鸟 CLI 时执行全局安装，确认能显示 CLI 版本。 [紫鸟 CLI 安装指引](https://ziniao-open-prod.s3.cn-northwest-1.amazonaws.com.cn/ziniao-cli/SETUP.md)

   ```powershell
   node -v
   npm.cmd -v
   npm.cmd install -g @ziniao-open/cli
   ziniao-cli.cmd --version
   ```

3. 打开紫鸟客户端并登录。已有可用 CLI 授权时直接验证。首次授权用 `ziniao-cli.cmd config init --new`。终端给出链接后用本机浏览器打开并完成授权或审批。已有 API Key 时运行 `ziniao-cli.cmd config init`，由用户在本机交互提示中输入。 [紫鸟 CLI 授权指引](https://ziniao-open-prod.s3.cn-northwest-1.amazonaws.com.cn/ziniao-cli/SETUP.md)
4. 授权后运行 `ziniao-cli.cmd doctor` 和 `ziniao-cli.cmd store list`，确认 CLI 配置与 API Key 检查通过、目标紫鸟环境可见。CLI 列表和 Seller Center 登录分别核验。 [紫鸟 CLI 验证指引](https://ziniao-open-prod.s3.cn-northwest-1.amazonaws.com.cn/ziniao-cli/SETUP.md)

## 影刀运行条件

- 使用含 `tiktok_runtime.zip` 资源的「TikTok印尼_多店批量上架」应用，`batch_publish` 是打包版入口。更新已有应用时使用该版本配套的 `batch_publish.py` 和 ZIP。当前应用版本通过已授权分发渠道取得。打包版从应用资源加载代码，允许批次放在不同盘符。
- 在紫鸟插件中心给目标店铺分配「影刀RPA」，并在影刀的「头像 → 工具 → 自动化插件」登记紫鸟自定义浏览器。检查目标店铺的 Seller Center 登录，以及影刀内置 Python 能导入 `openpyxl`。 [影刀自定义浏览器帮助](https://www.yingdao.com/yddoc/rpa/zh-CN/857166180997140480)
- 新电脑用所选批次的真实目录验证文件可读，正式运行还需要回执目录可写。在核验阶段用离线预检，影刀「运行」选定批次后会提交商品。

## 旧批次换机

结束旧电脑的同批任务后再交接。新旧电脑使用同一个共享批次和回执目录，或复制完整批次及其 `.tiktok-state`。打包版默认使用批次下的 `.tiktok-state`。如已配置 `TIKTOK_LISTING_STATE_DIR` 或 `state_dir`，以实际生效的共享路径为准。旧版回执位于项目 `.listing-state`，切换前将相关店铺的 JSON 回执按原层级迁移，保留已确认和待核对记录。若目标已有不同记录，报告冲突并保留双方。

按紫鸟环境、Seller Center 店铺和款号核对回执身份。清单预检通过后，另报已确认、待核对和没有回执的款数。旧批次应有回执但目标为空时，先找回原回执目录，避免把已提交过的商品当成新款。待核对回执保留给正式流程复查。移交时明确实际使用的批次和回执路径。
