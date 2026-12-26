# SignalShelf
[在线试用 / Live demo](https://sfn-lang.github.io/signalshelf/)

Local-first feedback workspace for product decisions. One HTML file; no build, server or account.

把零散的反馈原话整理成可讨论的决策线索。面向独立开发者和小团队的单人 MVP，不把一条记录算作一个用户。

![SignalShelf 示例界面（合成数据）](demo.png)

## 快速开始
下载本仓库，双击打开 index.html；无需安装或注册。

## 能做什么
- 记录反馈、主题和来源，按影响与成本评估，并跟踪状态。
- 搜索、编辑和删除记录；支持 JSON 备份与恢复。

## 数据与边界
数据只保存在当前浏览器的 localStorage，不会自动同步。清除浏览器数据可能导致丢失，请定期导出备份。
评分是主观讨论工具，不代表用户数或经过验证的优先级；目前不支持多人协作或自动归因。

## 验证与下一步
已用 Edge 手工测试新增、编辑、删除、搜索、刷新及备份恢复；尚未做跨浏览器或真实用户验证。
候选方向：访谈使用者、补充自动化测试和可访问性检查。欢迎通过 Issue 描述场景、复现步骤和预期。

## 备份恢复
导入会替换当前数据并取消未保存的编辑。先导出旧数据；备份为明文 JSON，请妥善保管。
