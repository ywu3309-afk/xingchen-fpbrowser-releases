# 星辰指纹浏览器 · 发布与自动更新仓库

本目录是公开发布仓库的本地暂存清单，用于分发安装包和自动更新清单。只放安装包、更新清单和版本说明，不放账号、Cookie、API Key、代理或用户数据。

> 状态：**v0.2.48 已发布**，GitHub Release 资产经 API 回读校验，远端 `latest.json` 与源码仓库由发布脚本同步。

## 最新版本（v0.2.48）

- 发布页：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases/tag/v0.2.48>
- 本地安装包：`dist\星辰指纹浏览器-Setup-0.2.48-x64.exe`；上传 Release 使用约定名称 `xingchen-fpbrowser-Setup-0.2.48-x64.exe`
- 文件大小：199,366,695 字节
- SHA-256：`3AB773F9AF5536340039FBEC72AF5BE3A27BF305B747557005C6DC62F6A0F5DE`
- 自动更新清单：<https://raw.githubusercontent.com/ywu3309-afk/xingchen-fpbrowser-releases/main/latest.json>
- 所有版本：<https://github.com/ywu3309-afk/xingchen-fpbrowser-releases/releases>

安装包为 Windows x64 安装/覆盖升级程序。静默安装参数：`/S`。覆盖安装保留 `%APPDATA%\chuhaimao-fpbrowser` 中的环境、配置、API Key 与 AI 历史。

## v0.2.48 更新内容

- 本地团队管理升级：团队页「添加本地成员」填写姓名、邮箱、可选初始密码与角色（员工 / 经理 / 管理员），成员保存在本机团队存储，不需要邀请码或邮箱验证；可编辑角色、授权可见分组和启用状态，owner 固定不可修改删除。
- 成员分组与操作审计：成员分组支持创建、改名、更新权限、删除，内置分组和仍有成员的分组受保护；成员、分组、环境、代理、扩展、RPA 与本机 API 写操作写入团队操作日志，团队页「操作日志」可查看。
- 团队共享扩展库离线化：扩展中心「共享到团队」复制到 `userData\team-extensions`；团队共享库从本机读取并支持安装、重新安装、删除，不经过远端账号或云存储。
- Local API v1/v2 团队扩展：`/api/v1/team/logs` 与 `/api/v2/team/logs`；`/api/v2/user-group/create|update|delete`；既有 `/api/v2/user/*` 成员接口保留。
- 保留 0.2.47 的增强工具（备份 / Cookie Robot / 打开队列 / 导入导出 / 本地成员）、85 工具 MCP、AI Agent 技能、AI 接入、RPA、指纹与代理能力。

## 版本历史

- v0.2.48：本地团队管理、成员分组、操作日志、离线共享扩展库、Local API 团队扩展。
- v0.2.47：增强工具（备份 / Cookie Robot / 队列 / 导入导出 / 本地成员）+ 85 工具 MCP + AI Agent 技能 + Local API 补齐。
- v0.2.46：AI 浏览器工具（MCP）11 工具 + AI 接入面板。
- v0.2.45：AI 接入 + WorkBuddy 本机网关 + 自动更新。
- v0.2.44：AI 接入 + 自动更新完整版。
- v0.2.43：自动更新入口与整包更新链路验证版。
- v0.2.42：品牌与离线本地授权版。
