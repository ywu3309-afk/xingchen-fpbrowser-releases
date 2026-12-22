# 星辰指纹浏览器 · 发布与自动更新仓库

这是星辰指纹浏览器（Windows x64 本地授权版）的公开发布仓库，用于分发安装包和自动更新清单。本仓库只放安装包、更新清单和版本说明，不放账号、Cookie、API Key、代理或用户数据。

## 直接下载最新版本

- 最新安装包：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/latest>
- 自动更新清单：<https://raw.githubusercontent.com/ywu3309-afk/xingchen-fpbrowser-releases/main/latest.json>
- 所有版本：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases>

安装包为 Windows x64 安装/覆盖升级程序。静默安装参数：`/S`。

## 自动更新清单格式

软件启动 15 秒后检查 `latest.json`，之后每 6 小时检查一次；发现 `version` 高于当前版本后自动下载安装包，校验大小与 SHA-256，下载完成后在顶部更新入口提示「重启安装」。

```json
{
  "version": "0.2.43",
  "date": "2026-12-22",
  "publishedAt": "2026-12-22T06:31:00Z",
  "notes": ["版本更新内容"],
  "asset": {
    "name": "xingchen-fpbrowser-Setup-0.2.43-x64.exe",
    "url": "https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/download/v0.2.43/xingchen-fpbrowser-Setup-0.2.43-x64.exe",
    "size": 223500003,
    "sha256": "64CED1761F24CC04D23AEDCFE91D014D1B57F5047F98AFB67A57896A0B2A5B83"
  }
}
```

## v0.2.43 更新内容

- 新增自动更新入口：顶部更新按钮、设置页「检查更新」、帮助页「检查更新」与下载完成后的顶部横幅，打开后可查看当前版本、最新版本、下载进度和更新内容
- 启动 15 秒后静默检查更新，之后每 6 小时检查一次；发现新版本自动下载到本机 userData\updates，校验文件大小与 SHA-256 后提示「重启安装」
- 点击「重启安装」会先关闭运行中的环境，退出后由本机安装脚本静默覆盖当前安装目录，安装完成后自动重新打开软件；日志保存在 updates\install.log
- 更新来源改为 GitHub 发布仓库的 latest.json，下载地址只允许 HTTPS 与 GitHub 域名；更新过程不读取、不上传账号、Cookie、API Key、代理等本机数据
- 发布页可直接从更新弹窗打开，查看历史版本与安装包
