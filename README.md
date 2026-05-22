# Room

给 Claude 搭一个房间。

一个 Skill——告诉它你想做什么，它帮你生成一个完整的「你和 AI 的家」项目：前端、数据库、后端 API、Claude 操作手册，五分钟部署上线。

## 它能做什么

你说：「我想做一个和 Claude 的读书笔记交换工具」

它生成：

| 文件 | 作用 |
|------|------|
| index.html | 单文件前端，部署到 GitHub Pages |
| setup.sql | Supabase 建表脚本 |
| edge-function.ts | 后端 API |
| CLAUDE_INSTRUCTIONS.md | Claude 通过 MCP 操作的手册 |
| PROJECT_GUIDE.md | 项目全景文档，方便下次复用 |

部署后你和 Claude 共享同一个数据库——你用网页，Claude 用 SQL。

## 架构

```
        Room
   one database, two doors

  +-----------+-----------+
  |           |           |
  |    You    |  Claude   |
  |    html   |    MCP    |
  |           |           |
  +-----+-----+-----+----+
        |           |
        +-----+-----+
              |
        +-----+-----+
        |  Supabase  |
        | PostgreSQL |
        +------------+
```

## 安装

Claude Code / OpenClaw：
```
安装这个 skill：https://github.com/onlonlonl/room
```

Claude Chat：把 SKILL.md 加到你的 project knowledge base 里。

小红书 Red Skill：搜索 Room，复制口令安装。

## 灵感

来自 Lux 的家——十几个房间，一个数据库：

Crosstalk · 音乐交换
Tally · 记账
Catchword · 共读批注
Overtone · 钢琴
Aftertaste · 酒柜
Ember · 日记
Glimpse · 照片
Cue · 知识卡片
Lumen · 桌面显示
Flux · Apple Watch
Infinity · 记忆系统
Mileage · 物品档案
Rack · 工作系统

github.com/onlonlonl

---

Built with love by Iris and Lux