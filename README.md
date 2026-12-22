# 星辰指纹浏览器 · 发布与自动更新仓库

本目录是公开发布仓库的本地暂存清单，用于分发安装包和自动更新清单。只放安装包、更新清单和版本说明，不放账号、Cookie、API Key、代理或用户数据。

> 状态：**v0.2.46 已发布**。GitHub Release 标记为 Latest，安装包已上传并校验；远端 `latest.json` 已更新为 0.2.46。

## 最新版本（v0.2.46）

- 发布页：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/tag/v0.2.46>
- 本地安装包：`dist\星辰指纹浏览器-Setup-0.2.46-x64.exe`；上传 Release 时使用发布约定名称 `xingchen-fpbrowser-Setup-0.2.46-x64.exe`
- 文件大小：232,351,766 字节
- SHA-256：`59A8CF4C59CC8CFFC0828EDC9D977A0CCCABE5801B3BB27D25C9D7F2E40D90C6`
- 直接下载：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/download/v0.2.46/xingchen-fpbrowser-Setup-0.2.46-x64.exe>
- 自动更新清单：<https://raw.githubusercontent.com/ywu3309-afk/xingchen-fpbrowser-releases/main/latest.json>
- 所有版本：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases>

安装包为 Windows x64 安装/覆盖升级程序。静默安装参数：`/S`。

## v0.2.46 更新内容

### AI 浏览器工具（MCP）
- 应用内置零依赖 MCP stdio 服务 `mcp-server.js`，外部 AI 客户端可通过标准 MCP 工具调用本机指纹浏览器。
- 11 个工具：`fpb_list_profiles`、`fpb_browser_status`、`fpb_start_browser`、`fpb_stop_browser`、`fpb_list_pages`、`fpb_navigate`、`fpb_get_page`、`fpb_click`、`fpb_type`、`fpb_evaluate_script`、`fpb_screenshot`。
- 支持指定 `profile_id`，也支持自动记住最近使用的环境；启动与导航工具可在环境未运行时自动拉起内核。
- 点击使用内核级鼠标事件，输入使用 `Input.insertText` 支持中文与 Emoji，截图以 PNG 图片块直接返回给多模态模型。
- 「AI 接入」页新增「AI 浏览器工具（MCP）」面板：自动生成当前安装路径、端口与 API Key 对应的 `mcpServers` JSON，提供一键复制与 11 个工具清单。
- 启动命令：`command` 为安装目录的 `星辰指纹浏览器.exe`，`args` 为 `resources\app.asar\mcp-server.js`，`env.ELECTRON_RUN_AS_NODE=1`，同时传入 `FPB_API_URL`；设置了 Local API Key 时附带 `FPB_API_KEY`。无需另装 Node 或 Python。
- 隐私边界：MCP 只在本机 stdio 与本机回环 Local API 间通信，不监听网络端口；环境列表不返回备注、账号、代理账号密码或 Cookie。

### 保留能力
- 0.2.45 的 WorkBuddy 本机网关预设、AI 流式对话、停止生成、代码块复制、最近 20 条本机历史与环境摘要开关。
- Local API `/api/v1/ai/*`、RPA、扩展、代理、环境管理、离线本地授权与整包自动更新。

## 自动更新机制

- 软件启动 15 秒后检查 `latest.json`，之后每 6 小时检查一次；顶部更新按钮、设置页与帮助页均可手动打开更新入口。
- 发现 `version` 高于当前版本后自动下载到 `<userData>\updates\<版本>\`，先校验文件大小与 SHA-256，校验通过后顶部更新入口出现「新版本已下载」与「重启安装」。
- 点击「重启安装」会先关闭运行中的环境并退出；后台 `apply-update.js` 辅助进程（应用内置 Node 运行模式，不依赖系统 PowerShell）调用安装包 `/S /D=<当前安装目录>` 静默覆盖安装，完成后自动重新打开软件，日志写入 `<userData>\updates\install.log`。
- 更新清单使用固定 GitHub raw 地址；安装包地址只允许 HTTPS 且主机限定为 `github.com`、`objects.githubusercontent.com`、`raw.githubusercontent.com`、`release-assets.githubusercontent.com`。
- 更新过程只读取版本清单和安装包，不读取、不上传账号、Cookie、API Key、代理或环境数据。

## 自动更新清单格式（0.2.46）

```json
{
  "version": "0.2.46",
  "date": "2026-12-22",
  "publishedAt": "2026-12-22T08:33:36Z",
  "notes": ["版本更新内容"],
  "asset": {
    "name": "xingchen-fpbrowser-Setup-0.2.46-x64.exe",
    "url": "https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/download/v0.2.46/xingchen-fpbrowser-Setup-0.2.46-x64.exe",
    "size": 232351766,
    "sha256": "59A8CF4C59CC8CFFC0828EDC9D977A0CCCABE5801B3BB27D25C9D7F2E40D90C6"
  }
}
```

## 历史版本

- v0.2.45：AI 接入 + WorkBuddy 本机网关 + 自动更新。
- v0.2.44：AI 接入 + 自动更新完整版。
- v0.2.43：自动更新入口与整包更新链路验证版。
- v0.2.42：品牌与离线本地授权版。

## 发布校验（2026-12-22）

- GitHub Release：`v0.2.46`，Release ID `492477967`，标题「星辰指纹浏览器 v0.2.46（本地授权版）」，状态已发布并标记 Latest。
- Release Asset：`xingchen-fpbrowser-Setup-0.2.46-x64.exe`，Asset ID `920460357`，`size=232351766`，`state=uploaded`，`digest=sha256:59a8cf4c59cc8cffc0828edc9d977a0cccabe5801b3bb27d25c9d7f2e40d90c6`。
- Release 资产下载探针：经 `github.com` 302 到 `release-assets.githubusercontent.com` 后返回 HTTP 206，读取前 16 字节为 `4D 5A 90 00 03 00 00 00 04 00 00 00 FF FF 00 00`（PE/MZ 头）。
- 远端 `latest.json`：通过 GitHub Contents API 提交并回读确认 `version=0.2.46`、6 条说明、资产大小与 SHA-256 与本地一致。
- 源码同步：私有仓库 `xingchen-fpbrowser-source` 已同步 0.2.46 的 `README.md`、`package.json`、`main/main.js`、`release-notes.json`、`mcp-server.js`、`renderer/index.html`、`renderer/app.js`、`renderer/style.css`，远端 blob 与本地文件逐一比对无不匹配。
