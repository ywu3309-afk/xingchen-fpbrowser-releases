# 星辰指纹浏览器 · 发布与自动更新仓库

本目录是公开发布仓库的本地暂存清单，用于分发安装包和自动更新清单。只放安装包、更新清单和版本说明，不放账号、Cookie、API Key、代理或用户数据。

> 状态：**v0.2.53 已发布**，Release id `501167051`，asset id `959675352`；GitHub API 回读资产大小/摘要一致，Range 下载探测返回 HTTP 206，Content-Range `bytes 0-15/199414522`，前 16 字节 `4D5A90000300000004000000FFFF0000`（MZ）；远端 `latest.json` 与源码仓库由发布脚本同步。

## 最新版本（v0.2.53）

- 发布页：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/tag/v0.2.53>
- 本地安装包：`dist\星辰指纹浏览器-Setup-0.2.53-x64.exe`；上传 Release 使用约定名称 `xingchen-fpbrowser-Setup-0.2.53-x64.exe`
- 文件大小：199,414,522 字节
- SHA-256：`ECD3439A3225EACB108191E018B93404ACE9477A33A684621CAE89CF35050856`
- 程序集 `app.asar`：6,794,058 字节，SHA-256 `2B102096089A7C4C69B178E3928941ED4A2A87B91F8A547B2A8F60EA7806CB14`
- 自动更新清单：<https://raw.githubusercontent.com/ywu3309-afk/xingchen-fpbrowser-releases/main/latest.json>
- 所有版本：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases>

安装包为 Windows x64 安装/覆盖升级程序。静默安装参数：`/S`。覆盖安装保留 `%APPDATA%\chuhaimao-fpbrowser` 中的环境、配置、API Key、AI 历史、团队数据与已安装扩展。

## v0.2.53 更新内容

- Chrome 应用商店：扩展中心新增「Chrome 应用商店」入口，按关键词搜索公开扩展（名称、评分、简介、图标、32 位 ID、商店链接），一键下载公开 CRX 并安装到本机扩展中心；不登录、不携带 Cookie，不绕过付费或地区限制。
- 商店更新检查：逐个拉取已安装的商店扩展最新 CRX 并读取 manifest 版本与本地版本比对，只列出可更新项；在弹窗点「更新」或调用接口按同一 ID 重新安装即可更新，不自动静默覆盖、不批量自动更新。
- 自动化接口：Local API 新增 `GET /api/v1/store/search?q=&limit=`、`POST /api/v1/store/install {id}`、`POST /api/v1/store/updates {ids?}`；MCP 由 101 个工具增至 104 个（新增 `fpb_store_search`、`fpb_store_install`、`fpb_store_updates`）。
- 扩展解析健壮性：`ExtensionManager.addFromBuffer` 复用 CRX3/zip 校验与解包路径；商店安装校验 CRX ID 与请求 ID 一致，下载/解包失败返回明确错误，不破坏已安装版本。
- 保留 0.2.52 的环境模板与批量创建/批量运维、TOTP 2FA、DPAPI 字段级加密、Local API 限流/允许列表，以及 0.2.51/0.2.50 能力。
- 逐项对照：`docs/AdsPower-Feature-Matrix.md/.csv`（99 条：已有 61 / 部分 20 / 缺失 9 / 边界 9）。

## 验证摘要（v0.2.53）

- 安装包静默安装到隔离目录 `installed-053` 退出码 0；主程序 0.2.53、`/status` 返回 version=0.2.53、kernel=156.0.8078.43；安装版 `app.asar` 与 `dist/app.asar` 相同（6,794,058 字节，SHA-256 `2B102096089A7C4C69B178E3928941ED4A2A87B91F8A547B2A8F60EA7806CB14`）。
- `audit-053-store.json` **19/19**：Local API 非法 ID 拒绝；商店搜索返回 Tampermonkey 4.8/简介/PNG data URI/链接；真实 UI 搜索并安装 Tampermonkey 5.5.1（86 文件、MV3）；Local API 与真实 UI 检查更新（1.0.0→5.5.1）并点击更新恢复；MCP HTTP 与打包内 stdio 均为 104 工具且调用 `fpb_store_search`/`fpb_store_updates` 成功；截图 `audit-store-053.png`。
- `test_052_core.js` 在 0.2.53 源码重新运行 **5/5**；0.2.52 安装版综合审计 `audit-052-installed.json` 的 **61/61** 作为上一版本基线保留，未在 0.2.53 全量重跑。
- 发布后 Range 探测：HTTP 206，`Content-Range: bytes 0-15/199414522`，前 16 字节 `4D5A90000300000004000000FFFF0000`，最终主机 `release-assets.githubusercontent.com`；Release 资产 API 回读 state=uploaded、size=199414522、digest=sha256:ecd3439a3225eacb108191e018b93404ace9477a33a684621cae89cf35050856。
- 未重跑：0.2.52 61 项全量、0.2.51 RPA AI 步骤 11 项、0.2.50 AI Agent 31 项/兼容 API 6 步/团队身份 11 步。
- 仍缺：TLS/JA3 自定义密码套件、device_name/MAC/battery（内核未改，未伪造）、多内核/Firefox/多平台、商店账号登录/私有付费扩展/后台自动静默更新/批量更新、cron/weekly 调度、验证码求解、AI Agent 定时/多环境批量；云端云同步/计费/供应商代理资源池为边界。
- AdsPower 侧为静态拆解与官方页面：未启动原程序、未抓 SaaS 流量、未运行 SunBrowser、未反汇编 chrome.dll。
