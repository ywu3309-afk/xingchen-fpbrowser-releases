# 星辰指纹浏览器 · 发布与自动更新仓库

本目录是公开发布仓库的本地暂存清单，用于分发安装包和自动更新清单。只放安装包、更新清单和版本说明，不放账号、Cookie、API Key、代理或用户数据。

> 状态：**v0.2.47 已发布**。GitHub Release 标记为 Latest，安装包已上传并校验；远端 `latest.json` 已更新为 0.2.47。

## 最新版本（v0.2.47）

- 发布页：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/tag/v0.2.47>
- 本地安装包：`dist\星辰指纹浏览器-Setup-0.2.47-x64.exe`；上传 Release 时使用发布约定名称 `xingchen-fpbrowser-Setup-0.2.47-x64.exe`
- 文件大小：236,686,941 字节
- SHA-256：`E242F1C706CB8C6364A6C7983D88EE21583CC6D6D445FD1ADC6CAFD3E1DC8F96`
- 直接下载：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/download/v0.2.47/xingchen-fpbrowser-Setup-0.2.47-x64.exe>
- 自动更新清单：<https://raw.githubusercontent.com/ywu3309-afk/xingchen-fpbrowser-releases/main/latest.json>
- 所有版本：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases>

安装包为 Windows x64 安装/覆盖升级程序。静默安装参数：`/S`。

## v0.2.47 更新内容

### 增强工具（左侧「增强工具」页）

- 缓存备份：手动备份选中环境；关闭时自动备份（持久化开关，每个环境保留最近 6 份）；列表可恢复（要求环境已关闭）与删除。
- Cookie Robot：多网址、停留范围/单位、访问次数、滚动与无头模式配置，加入任务队列后按环境启动内核后台访问并记录成功/失败与耗时。
- 打开队列：勾选环境顺序启动，显示状态、调试端口与失败原因，可停止/取消排队。
- 环境导入导出：导出全部环境 JSON；导入本程序 JSON 与 AdsPower 风格 JSON/CSV，保留代理（含 SSH 密钥/刷新 URL）、起始网址、账号与指纹配置。
- 本地团队成员：增删改查、三档角色组（管理员/经理/员工）、密码可选 SHA-256 哈希存储；owner 固定不可改删。

### AI 浏览器工具（MCP）85 个工具

- 11 个 `fpb_*` 原内核工具保持不变。
- 40 个 AdsPower 兼容命名工具：环境启停/增删改查、回收站 v2、分组、标签、代理库、成员与角色组、内核列表/补丁/下载、状态诊断（TCP+HTTP）。
- 34 个 RPA 工具：任务 CRUD、绑定环境、运行、取消、执行记录/详情/日志、全局 thread 读取保存、记录删除，以及云端独占流程/批次/分享名称。
- 14 个云端独占 RPA 工具固定返回 `LOCAL_API_UNSUPPORTED`；本地固定业务边界（内置内核下载、环境分享、固定空分类等）原样透传，不伪造成功。
- 启动方式：`command` 为安装目录 `星辰指纹浏览器.exe`，`args` 为 `resources\app.asar\mcp-server.js`，环境变量 `ELECTRON_RUN_AS_NODE=1` 与 `FPB_API_URL`（可带 `FPB_API_KEY`）；无需另装 Node/Python。

### AI Agent 技能与 Local API

- 「AI 接入」页新增「AI Agent 技能（本地 SKILL.md）」：内置 `xingchen-browser` 技能，可导出到 `~/.claude/skills/xingchen-browser/SKILL.md` 或复制技能提示词。
- Local API 新增成员/角色组、回收站 v2 list/restore、RPA 全局 thread、记录删除、动态代理离线零统计；全部绑定本机回环。

## 安装与升级

- 双击安装包，或静默安装：`星辰指纹浏览器-Setup-0.2.47-x64.exe /S`。
- 覆盖安装保留 `%APPDATA%\chuhaimao-fpbrowser` 中的环境、配置、API Key 与 AI 历史。
- 已安装 0.2.46 可通过应用内「检查更新」升级到 0.2.47。

## 版本历史

- v0.2.47：增强工具（备份/Cookie Robot/队列/导入导出/本地成员）+ 85 工具 MCP + AI Agent 技能 + Local API 补齐。
- v0.2.46：AI 浏览器工具（MCP）11 工具 + AI 接入面板。
- v0.2.45：AI 接入 + WorkBuddy 本机网关 + 自动更新。
- v0.2.44：AI 接入 + 自动更新完整版。
- v0.2.43：自动更新入口与整包更新链路验证版。
- v0.2.42：品牌与离线本地授权版。

## 发布校验（2026-12-22）

- GitHub Release：`v0.2.47` 已发布并标记 Latest。
- Release Asset：`xingchen-fpbrowser-Setup-0.2.47-x64.exe`，`size=236686941`，`state=uploaded`，`digest=sha256:e242f1c706cb8c6364a6c7983d88ee21583cc6d6d445fd1adc6cafd3e1dc8f96`。
- Release 资产下载探针：经 `github.com` 跳转后返回 HTTP 206，读取前 16 字节为 PE/MZ 头。
- 远端 `latest.json`：通过 GitHub Contents API 提交并回读确认 `version=0.2.47`、5 条说明、资产大小与 SHA-256 与本地一致。
- 源码同步：私有仓库 `xingchen-fpbrowser-source` 已同步 0.2.47 的 README.md、package.json、main/main.js、release-notes.json、mcp-server.js、renderer/index.html、renderer/app.js、renderer/style.css、main/local-api.js、main/store.js、main/ads-compat.js、preload.js；远端 blob 与本地文件逐一比对无不匹配。
