# 星辰指纹浏览器 · 发布与自动更新仓库

本目录是公开发布仓库的本地暂存清单，用于分发安装包和自动更新清单。只放安装包、更新清单和版本说明，不放账号、Cookie、API Key、代理或用户数据。

> 状态：**v0.2.52 已发布**，Release id `501146867`，asset id `959563645`；GitHub API 回读资产大小/摘要一致，Range 下载探测返回 HTTP 206，Content-Range `bytes 0-15/199400646`，前 16 字节 `4D5A90000300000004000000FFFF0000`（MZ）；远端 `latest.json` 与源码仓库由发布脚本同步。

## 最新版本（v0.2.52）

- 发布页：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/tag/v0.2.52>
- 本地安装包：`dist\星辰指纹浏览器-Setup-0.2.52-x64.exe`；上传 Release 使用约定名称 `xingchen-fpbrowser-Setup-0.2.52-x64.exe`
- 文件大小：199,400,646 字节
- SHA-256：`FDBC6EFF9D64809DDABB0D12609CF8601C5D06F8AB6A23B6C3D58C5F922FAB50`
- 程序集 `app.asar`：6,088,143 字节，SHA-256 `09E8DFDD1F8C94B8A9621FA8D7DCAFAE2066AF1118C2D041C5428D7C8D5CD741`
- 自动更新清单：<https://raw.githubusercontent.com/ywu3309-afk/xingchen-fpbrowser-releases/main/latest.json>
- 所有版本：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases>

安装包为 Windows x64 安装/覆盖升级程序。静默安装参数：`/S`。覆盖安装保留 `%APPDATA%\chuhaimao-fpbrowser` 中的环境、配置、API Key、AI 历史与团队数据。

## v0.2.52 更新内容

- 环境模板与批量创建：保存/套用/删除环境模板（分组、代理、指纹基线、标签、启动页、账号、扩展；不下发 Cookie）；新建数量 1-100，四种名称规则（名称 1 / 名称-1 / 1-名称 / 名称-01），每个环境独立指纹。
- 批量运维：批量改代理（自定义/代理库/直连，运行中自动重启并保留 windowBounds）、批量加/去标签、批量移动分组、批量清缓存/站点数据；主进程单入口 + Local API + MCP，返回 updated/restarted/keptBounds/skipped/failed 统计。
- 本地成员两步验证：TOTP（RFC 6238，SHA-1/6 位/30 秒）、8 个一次性恢复码（仅哈希）、恢复码/动态码登录、密码+动态码关闭、管理员重置；连续 5 次密码或动态码错误锁定 15 分钟；新设备/失败/开关/恢复码使用/重置安全告警与登录设备管理。
- 凭据字段级加密：Windows DPAPI（Electron safeStorage）加密代理密码、刷新链接、SSH 密码/私钥/口令短语（环境内联代理、代理库、模板）与 TOTP 密钥/待绑定密钥；data.json / state.json 只存 enc:v1 密文，重启后解密恢复。
- Local API 治理：默认 600 次/分钟/IP 滑动窗口限流（0=不限，超限 429 + Retry-After），可热更新且参数变更清空旧桶；来源 IP/CIDR 允许列表仅放行回环地址。
- 自动化接口：新增环境模板/批量/安全 Local API；MCP 由 95 工具增至 101（新增 6 个：fpb_env_templates、fpb_env_template_save、fpb_env_template_delete、fpb_env_create_batch、fpb_env_batch_update、fpb_security_status）。
- 保留 0.2.51 指纹体检/一键修复、内核版本识别、RPA AI 步骤与 0.2.50 AI Agent、策略审批、MCP HTTP/stdio、团队身份/权限、扩展中心、v1/v2 Local API。
- 逐项对照：`docs/AdsPower-Feature-Matrix.md/.csv`（99 条：已有 60 / 部分 20 / 缺失 10 / 边界 9）。

## 验证摘要（v0.2.52）

- 安装包静默安装到隔离目录 `installed-052` 退出码 0；安装版 `app.asar` 与 `dist/app.asar` 相同（SHA-256 `09E8DFDD1F8C94B8A9621FA8D7DCAFAE2066AF1118C2D041C5428D7C8D5CD741`，6,088,143 字节）；主程序 0.2.52.0；`/status` 返回 version=0.2.52、kernel=156.0.8078.43。
- `test_052_core.js` 5/5；`audit-052-installed.json` 61/61（真实 UI 模板/批量创建/安全中心 + IPC 批量运维 + 真实浏览器改代理重启保位 + HTTP/stdio MCP 101 工具 + TOTP 全链路 + DPAPI 密文/重启解密 + 限流/允许列表 + 设置持久化）；截图 `audit-security-052.png`。
- 发布后 Range 探测：HTTP 206，`Content-Range: bytes 0-15/199400646`，前 16 字节 `4D5A90000300000004000000FFFF0000`，最终主机 `release-assets.githubusercontent.com`；Release 资产 API 回读 state=uploaded、size=199400646、digest=sha256:fdbc6eff9d64809ddabb0d12609cf8601c5d06f8ab6a23b6c3d58c5f922fab50。
- 未重跑：0.2.51 RPA AI 步骤 11 项、0.2.50 AI Agent 31 项/兼容 API 6 步/团队身份 11 步；这些旧审计在其对应版本通过，未在 0.2.52 重跑完整脚本。
- 仍缺：TLS/JA3 自定义密码套件、device_name/MAC/battery（内核未改，未伪造）、多内核/Firefox/多平台、Chrome Web Store 搜索/安装/自动更新、cron/weekly 调度、验证码求解、AI Agent 定时/多环境批量；云端云同步/计费/供应商代理资源池为边界。
- AdsPower 侧为静态拆解与官方页面：未启动原程序、未抓 SaaS 流量、未运行 SunBrowser、未反汇编 chrome.dll。
