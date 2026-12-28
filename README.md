# 星辰指纹浏览器 · 发布与自动更新仓库

本目录是公开发布仓库的本地暂存清单，用于分发安装包和自动更新清单。只放安装包、更新清单和版本说明，不放账号、Cookie、API Key、代理或用户数据。

> 状态：**v0.2.50 已发布**，Release id `501050720`，GitHub API 回读资产大小/摘要一致，Range 下载探测返回 HTTP 206 且前两字节为 `MZ`；远端 `latest.json` 与源码仓库由发布脚本同步。

## 最新版本（v0.2.50）

- 发布页：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/tag/v0.2.50>
- 本地安装包：`dist\星辰指纹浏览器-Setup-0.2.50-x64.exe`；上传 Release 使用约定名称 `xingchen-fpbrowser-Setup-0.2.50-x64.exe`
- 文件大小：199,388,358 字节
- SHA-256：`259E6FDBC0CB94D5B9C5C7A7F9E1DE7A986329BAB34B7599BDB1884E94905B0D`
- 自动更新清单：<https://raw.githubusercontent.com/ywu3309-afk/xingchen-fpbrowser-releases/main/latest.json>
- 所有版本：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases>

安装包为 Windows x64 安装/覆盖升级程序。静默安装参数：`/S`。覆盖安装保留 `%APPDATA%\chuhaimao-fpbrowser` 中的环境、配置、API Key 与 AI 历史。

## v0.2.50 更新内容

- AI 任务 Agent：10 个浏览器工具（状态/标签页/导航/读页/点击/输入/按键/等待/截图/页面脚本），自然语言操作所选环境；开始/暂停/继续/取消、步数上限、历史任务与 JSON/Markdown/CSV 导出。
- 站点策略与逐步审批：规则可按完整域名或 `*.domain` 匹配、最长规则优先；只读工具直接执行，交互工具按站点策略，页面脚本始终审批；拒绝原因回传模型并记入事件。
- 任务密钥仅内存保存：`{{secret:名称}}` 调用前替换，步骤参数保留占位符，结果、回复、错误与导出统一脱敏。
- MCP HTTP：`127.0.0.1:50326`（占用自动顺延），Streamable HTTP 与旧版 HTTP+SSE 双传输；每会话独立子进程，支持 `?profile=`，DELETE 回收；MCP 93 工具（新增 8 个 `fpb_ai_agent_*`）。
- Local API：新增 `/api/v1/ai/agent/*`；保留 v1/v2 全部本地 API 与 0.2.49 团队身份/权限、成员并发、敏感字段脱敏。
- 逐项对照：`AdsPower-功能对照与迁移矩阵.md/.csv`（99 条，含 AdsPower 证据、星辰现状、迁移决策与验证方式）。

## 版本历史

- v0.2.50：AI 任务 Agent、站点审批、任务密钥脱敏、MCP HTTP 双传输、93 工具。
- v0.2.49：本地成员独立登录、主进程权限/分组隔离、成员并发上限、敏感字段脱敏与成员密码哈希。
- v0.2.48：本地团队管理、成员分组、操作日志、离线共享扩展库、Local API 团队扩展。
- v0.2.47：增强工具（备份 / Cookie Robot / 队列 / 导入导出 / 本地成员）+ 85 工具 MCP + AI Agent 技能 + Local API 补齐。
- v0.2.46：AI 浏览器工具（MCP）11 工具 + AI 接入面板。
- v0.2.45：AI 接入 + WorkBuddy 本机网关 + 自动更新。
- v0.2.44：AI 接入 + 自动更新完整版。
- v0.2.43：自动更新入口与整包更新链路验证版。
- v0.2.42：品牌与离线本地授权版。
