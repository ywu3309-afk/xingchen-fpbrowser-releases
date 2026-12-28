# 星辰指纹浏览器 · 发布与自动更新仓库

本目录是公开发布仓库的本地暂存清单，用于分发安装包和自动更新清单。只放安装包、更新清单和版本说明，不放账号、Cookie、API Key、代理或用户数据。

> 状态：**v0.2.51 已发布**，Release id `501090312`，GitHub API 回读资产大小/摘要一致，Range 下载探测返回 HTTP 206 且前两字节为 `MZ`；远端 `latest.json` 与源码仓库由发布脚本同步。

## 最新版本（v0.2.51）

- 发布页：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/tag/v0.2.51>
- 本地安装包：`dist\星辰指纹浏览器-Setup-0.2.51-x64.exe`；上传 Release 使用约定名称 `xingchen-fpbrowser-Setup-0.2.51-x64.exe`
- 文件大小：199,376,681 字节
- SHA-256：`A435B50384E8A46D2C1B3C78D9A2A954CB21F645DA9D5AD998905FBE77C5ADBC`
- 自动更新清单：<https://raw.githubusercontent.com/ywu3309-afk/xingchen-fpbrowser-releases/main/latest.json>
- 所有版本：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases>

安装包为 Windows x64 安装/覆盖升级程序。静默安装参数：`/S`。覆盖安装保留 `%APPDATA%\chuhaimao-fpbrowser` 中的环境、配置、API Key 与 AI 历史。

## v0.2.51 更新内容

- 指纹体检与一键修复：环境编辑「指纹配置」新增「检查指纹 / 一键修复」，21 条规则、100 分制评分与逐项说明；可自动对齐内核主版本与 UA/Client Hints、修正屏幕/移动机型/语言/GPU/时区，不改传入对象，WebRTC/代理策略只提示不自动改。
- 内核版本识别修正：打包布局下正确识别 `156.0.8078.43`，默认指纹主版本对齐 156。
- Local API 新增 `POST /api/v1/fingerprint/check`、`/api/v1/fingerprint/autofix`；MCP 新增 `fpb_fingerprint_check`、`fpb_fingerprint_autofix`，工具数 93→95。
- RPA 新增「AI 生成 / 决策」步骤：提示词支持 `{{变量}}`、结果存变量、附带页面文本上限 0–12000 字、最大输出 Token 32–4096；脚本模式提供 `ai(prompt, opts)`；页面文本标记为不可信数据，日志只记字数，不记录正文与密钥。
- 保留 0.2.50 的 AI 任务 Agent、站点策略审批、任务密钥脱敏、MCP HTTP/stdio、团队身份/权限、RPA、扩展中心与 v1/v2 Local API。
- 逐项对照：`AdsPower-功能对照与迁移矩阵.md/.csv`（99 条：已有 56 / 部分 22 / 缺失 12 / 边界 9）。

## 验证摘要（v0.2.51）

- 安装包静默安装到隔离目录 `installed-051` 退出码 0；安装版 `app.asar` 与 `dist/app.asar` 相同（SHA-256 `F6249844A5271F7B4F72ED9C4619099AF5FC9E3E8F45543BCE1F9E7601DB0540`）；主程序 0.2.51.0；`/status` 返回 version=0.2.51、kernel=156.0.8078.43。
- `test_051_core.js` 9/9；`audit-051-installed.json` 27/27（真实 UI 点击 + Local API + MCP HTTP/stdio 95 工具）；`audit-051-rpa-ai.json` 11/11（真实浏览器执行 AI 步骤 + 本地 mock OpenAI 兼容模型 + 变量/日志/截图）；截图 `audit-fingerprint-health-051.png`。
- 发布 API 回读：Release id `501090312`、asset id `959338079`、state=uploaded、size=199,376,681、digest=`sha256:a435b50384e8a46d2c1b3c78d9a2a954cb21f645da9d5ad998905fbe77c5adbc`；Range 探测 HTTP 206、`Content-Range: bytes 0-15/199376681`、前 16 字节 `4D5A90000300000004000000FFFF0000`。

## 版本历史

- v0.2.51：指纹体检与一键修复、内核版本识别修正、RPA AI 步骤、MCP 93→95 工具。
- v0.2.50：AI 任务 Agent、站点审批、任务密钥脱敏、MCP HTTP 双传输、93 工具。
- v0.2.49：本地成员独立登录、主进程权限/分组隔离、成员并发上限、敏感字段脱敏与成员密码哈希。
- v0.2.48：本地团队管理、成员分组、操作日志、离线共享扩展库、Local API 团队扩展。
- v0.2.47：增强工具（备份 / Cookie Robot / 队列 / 导入导出 / 本地成员）+ 85 工具 MCP + AI Agent 技能 + Local API 补齐。
- v0.2.46：AI 浏览器工具（MCP）11 工具 + AI 接入面板。
- v0.2.45：AI 接入 + WorkBuddy 本机网关 + 自动更新。
- v0.2.44：AI 接入 + 自动更新完整版。
- v0.2.43：自动更新入口与整包更新链路验证版。
- v0.2.42：品牌与离线本地授权版。
