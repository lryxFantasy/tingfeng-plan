# 听风 · tingfeng-plan

> 这个工具是 **[单文件工具集](https://github.com/lryxFantasy/single-file-tools)** 的一员 —— 四个零依赖、离线可用的单文件 Web 工具，可从这里一次看全：<https://lryxfantasy.github.io/single-file-tools/>

一个安静的日常计划工具。任务、项目、重复规则、工作日日历，全部装在一个 HTML 文件里。

![screenshot](docs/screenshot.png)

> **在线体验**：[https://lryxfantasy.github.io/tingfeng-plan/](https://lryxfantasy.github.io/tingfeng-plan/)

## 它解决什么问题

计划工具最大的敌人是两个：一是「记起来太重」，二是「记了不看」。

这个工具刻意把录入成本压到最低——一行字加一个日期就能存一条任务，其余字段全部可选。同时它只做「今天该干什么」这一件事：打开就是今天，延期的自动标出来，做完的自动归档，不需要维护。

## 功能

**任务**

- 快速新增：标题 + 日期即可，项目、时间、备注、重要标记都可选
- 三种分类：工作 / 会议 / 重复工作，各带独立配色
- 逾期任务自动判定（`overdue`），红色日期 + 一个「延至今天」按钮一键改到今天
- 完成的收进底部「已完成」折叠区，带计数，不占今日列表
- 重要标记（星标）
- 暂停（`paused`）：暂时不想看的任务可以挂起，不参与逾期判定

**项目**

- 侧栏项目下拉，任务可归属到项目
- 项目内新建与删除
- 「无所属项目」作为兜底分组

**日历与工作日**

- 内置工作日判定，周末自动跳过
- 支持手工维护调休表（`calendarOverrides`），中国的调休补班日可以单独标出来
- 日历来源记录在 `calendarSource`，方便核对

**重复规则**

六种模式：

| 规则 | 含义 |
| --- | --- |
| `daily` | 每天 |
| `weekday` | 每个工作日（含调休补班） |
| `weekly` | 每周固定星期 |
| `weekly_last_workday` | 每周最后一个工作日（适合周报） |
| `monthly` | 每月，按首次日期的日号 |
| `monthly_first_friday` | 每月第一个周五 |

规则与任务实体是分开的两类数据：规则描述「什么时候生成」，任务描述「这一次要做的事」。规则面板可以暂停、改标题、改项目，已生成的历史任务不受影响。

**数据**

- 导入 / 导出 JSON（schema `serene-plan/v1.x`）
- **自动快照**：每次保存前把上一版压进 `serene_backup_history_v1`（保留最近 30 份），localStorage 写满时优先丢弃快照保住主数据；检测到缓存异常会自动从最近快照恢复
- 文件夹自动备份：用 File System Access API 记住一个本地文件夹，之后自动写盘（改动后 800 ms 防抖写一次，另有 30 分钟定时兜底）

**其他**

- 每天一句随机电影/书摘，纯粹的仪式感
- 全部数据存 localStorage，键前缀 `serene_`

## 使用

1. 下载 `index.html`
2. 双击用 Chrome / Edge 打开
3. 直接在「今天」里加任务

首次打开会载入一份示例数据（虚构的项目与任务），可以直接删掉换成自己的，也可以在设置里清空 localStorage 从空白开始。

> 文件夹自动备份依赖 File System Access API，只有 Chromium 系浏览器可用。首次需要手动选一次文件夹，之后浏览器会记住句柄。

## 技术说明

- 单个 HTML 文件，零依赖、零 CDN、零构建
- 数据模型：`tasks` / `projects` / `recurringRules` / `calendarOverrides` 四张表，全部是纯 JSON
- 重复任务用「规则 + occurrenceKey」防止重复生成同一实例
- `validRule()` 在导入时校验规则完整性（id / title / startDate / repeat），坏数据不会污染本地库
- 导出格式带 `schema` 与 `exportedAt` 版本字段，便于将来迁移

## 数据与隐私

所有数据只存在你自己的浏览器里，不上传、不同步、无账号。换机器用 JSON 导出/导入即可。

## 许可

MIT，见 [LICENSE](LICENSE)。
