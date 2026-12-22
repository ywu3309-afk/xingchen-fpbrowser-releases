# 星辰指纹浏览器 · 发布与自动更新仓库

本目录是公开发布仓库的本地暂存清单，用于分发安装包和自动更新清单。只放安装包、更新清单和版本说明，不放账号、Cookie、API Key、代理或用户数据。

> 状态：**v0.2.45 已发布**。GitHub Release 标记为 Latest，安装包已上传并校验；远端 `latest.json` 已更新为 0.2.45。

## 最新版本（v0.2.45）

- 发布页：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/tag/v0.2.45>
- 本地安装包：`dist\星辰指纹浏览器-Setup-0.2.45-x64.exe`；上传 Release 时使用发布约定名称 `xingchen-fpbrowser-Setup-0.2.45-x64.exe`
- 文件大小：232,343,111 字节
- SHA-256：`6F45894EE196DB7F1D343584B3E697A18D0C949088DB2A4FF07F13399DCC80AF`
- 直接下载：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/download/v0.2.45/xingchen-fpbrowser-Setup-0.2.45-x64.exe>
- 自动更新清单：<https://raw.githubusercontent.com/ywu3309-afk/xingchen-fpbrowser-releases/main/latest.json>
- 所有版本：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases>

安装包为 Windows x64 安装/覆盖升级程序。静默安装参数：`/S`。

## v0.2.45 更新内容

### WorkBuddy 本机网关
- 「WorkBuddy 本机网关」成为首个服务商预设：Base URL `http://127.0.0.1:8787/v1`，模型 `deepseek-v4.1-flash`。
- 配置区提示从 WorkBuddy 网关「设置 → API Key」复制密钥；测试连接返回 123 个模型并标出当前模型是否在列表中；拉取模型填入候选下拉。
- 本机默认 userData 已保存网关配置与系统加密密钥（92 字符密文，`apiKeyEnc=true`），重启安装版后 `hasApiKey=true`、`keyEncrypted=true`、页面「已就绪」，无需重新粘贴 Key；密钥绑定当前 Windows 用户，不随安装包分发。
- 网关名核对为 `deepseek-v4.1-flash`；上游无可用账号或列表外模型时直接显示错误，不再静默失败。

### 保留能力
- 0.2.44 的 AI 流式对话、停止生成、代码块复制、最近 20 条历史、环境摘要开关、Local API `/api/v1/ai/*` 与整包自动更新。
- 其他预设：DeepSeek、OpenAI、通义千问（兼容模式）、Kimi（Moonshot）、硅基流动、Ollama（本机）、自定义（OpenAI 兼容）。

## 自动更新机制

- 软件启动 15 秒后检查 `latest.json`，之后每 6 小时检查一次；顶部更新按钮、设置页与帮助页均可手动打开更新入口。
- 发现 `version` 高于当前版本后自动下载到 `<userData>\updates\<版本>\`，先校验文件大小与 SHA-256，校验通过后顶部更新入口出现「新版本已下载」与「重启安装」。
- 点击「重启安装」会先关闭运行中的环境并退出；后台 `apply-update.js` 辅助进程（应用内置 Node 运行模式，不依赖系统 PowerShell）调用安装包 `/S /D=<当前安装目录>` 静默覆盖安装，完成后自动重新打开软件，日志写入 `<userData>\updates\install.log`。
- 更新清单使用固定 GitHub raw 地址；安装包地址只允许 HTTPS 且主机限定为 `github.com`、`objects.githubusercontent.com`、`raw.githubusercontent.com`、`release-assets.githubusercontent.com`。
- 更新过程只读取版本清单和安装包，不读取、不上传账号、Cookie、API Key、代理或环境数据。

## 自动更新清单格式（0.2.45）

```json
{
  "version": "0.2.45",
  "date": "2026-12-22",
  "publishedAt": "2026-12-22T07:54:22Z",
  "notes": ["版本更新内容"],
  "asset": {
    "name": "xingchen-fpbrowser-Setup-0.2.45-x64.exe",
    "url": "https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/download/v0.2.45/xingchen-fpbrowser-Setup-0.2.45-x64.exe",
    "size": 232343111,
    "sha256": "6F45894EE196DB7F1D343584B3E697A18D0C949088DB2A4FF07F13399DCC80AF"
  }
}
```

## 历史版本

- v0.2.44：AI 接入 + 自动更新完整版（远端已发布）。
- v0.2.43：自动更新入口与整包更新链路验证版。
- v0.2.42：品牌与离线本地授权版。

## 发布校验（2026-12-22）

- GitHub Release：`v0.2.45`，Release ID `492438297`，标题「星辰指纹浏览器 v0.2.45（本地授权版）」，状态已发布并标记 Latest。
- Release Asset：`xingchen-fpbrowser-Setup-0.2.45-x64.exe`，Asset ID `920317882`，`size=232343111`，`state=uploaded`，`digest=sha256:6f45894ee196db7f1d343584b3e697a18d0c949088db2a4ff07f13399dcc80af`。
- 远端 `latest.json`：GitHub Contents API 提交 `5d25d101705b5d6d63016e8fcd2713b909912055`，文件 blob SHA `3b2f7dcf9a5cbe5b2b38e42f55f25508e114f113`；解析确认 `version=0.2.45`、6 条说明、资产大小与 SHA-256 与本地一致。
- 从构建机直连 `raw.githubusercontent.com` 仍被重置，因此清单通过 `api.github.com` 提交并回读确认；GitHub Release 下载地址使用 `github.com`，IPv4 访问返回 200。
- Release 资产下载探针：经 `github.com` 302 到 `release-assets.githubusercontent.com` 后返回 HTTP 206，读取前 16 字节为 `4D 5A 90 00 03 00 00 00 04 00 00 00 FF FF 00 00`（PE/MZ 头）。
- 源码同步：私有仓库 `xingchen-fpbrowser-source` 已同步 0.2.45 的 `README.md`、`package.json`、`main/ai.js`、`release-notes.json`、`renderer/index.html`、`renderer/app.js`，远端 blob 与本地文件逐一比对无不匹配。
