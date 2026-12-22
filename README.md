# 星辰指纹浏览器 · 发布与自动更新仓库

这是星辰指纹浏览器（Windows x64 本地授权版）的公开发布仓库，用于分发安装包和自动更新清单。本仓库只放安装包、更新清单和版本说明，不放账号、Cookie、API Key、代理或用户数据。

## 直接下载最新版本（v0.2.44）

- 最新安装包：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/download/v0.2.44/xingchen-fpbrowser-Setup-0.2.44-x64.exe>
- 文件大小：223,500,639 字节
- SHA-256：`8D411C8273C8A91163F1C834A4B2813BED50EADC093D65E362BB13B572693C02`
- 自动更新清单：<https://raw.githubusercontent.com/ywu3309-afk/xingchen-fpbrowser-releases/main/latest.json>
- 所有版本：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases>

安装包为 Windows x64 安装/覆盖升级程序。静默安装参数：`/S`。

## 自动更新机制

- 软件启动 15 秒后检查 `latest.json`，之后每 6 小时检查一次；顶部更新按钮、设置页与帮助页均可手动打开更新入口。
- 发现 `version` 高于当前版本后自动下载到 `<userData>\updates\<版本>\`，先校验文件大小与 SHA-256，校验通过后顶部更新入口出现「新版本已下载」与「重启安装」。
- 点击「重启安装」会先关闭运行中的环境并退出；后台 `apply-update.js` 辅助进程（应用内置 Node 运行模式，不依赖系统 PowerShell）调用安装包 `/S /D=<当前安装目录>` 静默覆盖安装，完成后自动重新打开软件，日志写入 `<userData>\updates\install.log`。
- 更新清单使用固定 GitHub raw 地址；安装包地址只允许 HTTPS 且主机限定为 `github.com`、`objects.githubusercontent.com`、`raw.githubusercontent.com`、`release-assets.githubusercontent.com`。
- 更新过程只读取版本清单和安装包，不读取、不上传账号、Cookie、API Key、代理或环境数据。

## 自动更新清单格式

```json
{
  "version": "0.2.44",
  "date": "2026-12-22",
  "publishedAt": "2026-12-22T06:40:00Z",
  "notes": ["版本更新内容"],
  "asset": {
    "name": "xingchen-fpbrowser-Setup-0.2.44-x64.exe",
    "url": "https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/download/v0.2.44/xingchen-fpbrowser-Setup-0.2.44-x64.exe",
    "size": 223500639,
    "sha256": "8D411C8273C8A91163F1C834A4B2813BED50EADC093D65E362BB13B572693C02"
  }
}
```

## v0.2.44 更新内容

### AI 接入
- 新增「AI 接入」页面：DeepSeek、OpenAI、通义千问兼容模式、Kimi/Moonshot、硅基流动、Ollama、自定义 OpenAI 兼容接口。
- 流式对话、停止生成、环境上下文开关、最近 20 条本机历史、代码块一键复制、模型列表拉取、连接测试与延迟显示。
- 配置与历史保存在 `<userData>\ai-config.json`、`<userData>\ai-history.json`；API Key 使用系统 safeStorage 加密，界面与状态接口只返回掩码。
- Local API 新增 `/api/v1/ai/status`、`config`、`test`、`models`、`chat`、`history`、`history/clear`。

### 自动更新
- 新增顶部更新入口、下载完成后的顶部横幅、设置页与帮助页的「检查更新」。
- 启动 15 秒后静默检查、每 6 小时复查；下载后校验大小与 SHA-256，在更新弹窗中查看版本说明并一键「重启安装」。
- 自动重启保留 `--shell-data-dir` 与 `--remote-debugging-port` 参数；下载中断会清理 `.part` 临时文件。
- 安装辅助进程改为应用内置 Node 运行模式，退出等待、静默覆盖安装与重启不依赖 Windows PowerShell。
- 修复旧版本更新已禁用的问题，`app-update.yml` 与 `updater.js` 统一指向本发布仓库。

## 历史版本
- v0.2.44：AI 接入 + 自动更新完整版。
- v0.2.43：自动更新入口与整包更新链路验证版。
- v0.2.42：品牌与离线本地授权版。
