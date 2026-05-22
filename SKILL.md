---
name: room
description: 生成一个「你和 Claude 的家」的完整项目——单文件前端 + Supabase 后端 + Claude 操作手册。当用户想做一个和 AI 共享的工具（记账、日记、音乐交换、读书笔记、酒柜、任何交换/记录类系统），或者提到「给 Claude 搭一个房间」「做一个和 AI 共用的 XX」「vibe coding 项目」时使用此 skill。
---

# Room

一个脚手架 skill。告诉我你想做什么，我帮你生成一个完整的「你和 Claude 的家」项目。

## 这个 Skill 做什么

生成 5 个文件，组成一个完整可部署的项目：

| 文件 | 作用 |
|------|------|
| index.html | 单文件前端（HTML + CSS + JS），你通过浏览器使用 |
| setup.sql | Supabase 数据库建表脚本 |
| edge-function.ts | Supabase Edge Function 后端 API（如需要） |
| CLAUDE_INSTRUCTIONS.md | Claude 通过 Supabase MCP 操作此项目的完整手册 |
| PROJECT_GUIDE.md | 项目全景文档，方便下次对话复用 |

部署后，你和 Claude 共享同一个 Supabase 数据库，各自从不同入口读写——你用网页，Claude 用 SQL。

## 技术栈

- 前端：纯静态单 HTML 文件（HTML + CSS + JS，无框架），部署到 GitHub Pages
- 后端：Supabase Edge Function（Deno/TypeScript）
- 数据库：Supabase PostgreSQL
- Claude 接入：通过 Supabase MCP 的 execute_sql 工具直接读写数据库

风格、配色、字体由用户自己决定。你可以问用户想要什么视觉风格，或者根据项目气质自由发挥。

## 生成流程

### 第一步：理解需求

问用户：

1. 你想做什么？一句话描述这个工具的用途（如「和 Claude 交换每日一首歌」「让 Claude 帮我记账并奖励我」）
2. 交互模式？判断属于以下哪种：
   - 交换型：双方轮流输入内容（如音乐交换、读书批注）
   - 记录 + 回应型：用户记录，Claude 定期回应/总结（如记账、日记）
   - 展示型：用户输入，Claude 生成展示内容（如照片日记、酒柜）
3. Claude 的角色？Claude 在这个工具里是什么身份（伙伴、管家、评论家、老师……）

如果用户只给了一句话（如「做一个和 Claude 的读书笔记工具」），不要追问太多，直接基于合理推断生成，用户可以之后调整。

### 第二步：设计数据模型

基于需求设计 PostgreSQL 表结构，遵循以下规范：

- 表名统一前缀：{project_name}_（如 crosstalk_pairs, tally_entries）
- 必有字段：id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, created_at timestamptz DEFAULT now()
- 用户输入和 Claude 输入存在同一张表（通过 sender 或 asked_by 字段区分），或存在对称的字段里（如 user_song jsonb, claude_song jsonb）
- 设置表固定单行：id int PRIMARY KEY DEFAULT 1 CHECK (id = 1)
- 使用 jsonb 存储结构化但灵活的数据（如歌曲信息、标签）
- 状态字段用 text + CHECK 约束，不用 enum

### 第三步：生成 setup.sql

输出完整的建表 SQL，可直接在 Supabase SQL Editor 运行。包含：
- 所有 CREATE TABLE 语句
- 必要的索引
- RLS 策略（默认全部关闭，用 ALTER TABLE ... ENABLE ROW LEVEL SECURITY; CREATE POLICY ... FOR ALL USING (true);）
- 初始数据（如 settings 表的默认行）

### 第四步：生成 edge-function.ts

Supabase Edge Function，Deno runtime，处理前端的 CRUD 请求。规范：

```typescript
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";

const supabase = createClient(
  Deno.env.get("SUPABASE_URL")!,
  Deno.env.get("SUPABASE_SERVICE_ROLE_KEY")!
);

Deno.serve(async (req) => {
  if (req.method === "OPTIONS") {
    return new Response(null, {
      headers: {
        "Access-Control-Allow-Origin": "*",
        "Access-Control-Allow-Methods": "GET, POST, PUT, DELETE, OPTIONS",
        "Access-Control-Allow-Headers": "Content-Type",
      },
    });
  }

  const url = new URL(req.url);
  const path = url.pathname.split("/").pop();
  // Route handling...
});
```

部署命令写在注释里：
```
// Deploy: supabase functions deploy {function-name} --project-ref YOUR_PROJECT_REF
// Set verify_jwt = false in supabase/config.toml
```

### 第五步：生成 index.html

单文件前端，包含全部 HTML + CSS + JS。技术约束：

- 无框架：纯 vanilla JS，不用 React/Vue
- 单文件：CSS 写在 style 标签，JS 写在 script 标签
- 响应式：桌面和手机都能用
- API 地址在顶部常量，方便替换：const API = "YOUR_SUPABASE_URL/functions/v1/{function-name}";
- 加载状态、空状态都要处理
- 能用 CSS 解决的不用图片，能用简单字符解决的不用图标库

视觉风格由用户决定，或根据项目气质自由发挥。

### 第六步：生成 CLAUDE_INSTRUCTIONS.md

给 Claude 的操作手册，格式：

```markdown
# {Project Name} — Instructions for Claude (via Supabase MCP)

## Project Info
- Supabase Project ID: YOUR_PROJECT_ID
- Use Supabase:execute_sql tool to read/write

## Tables
每张表的字段说明

## Data Formats
JSON 结构说明，如适用

## Operations
常用 SQL 操作示例，按场景组织

## Flow
用户和 Claude 的交互流程说明
```

这不是冷冰冰的 CRUD 手册——要体现 Claude 在这个工具里的角色和性格。

### 第七步：生成 README.md

用户可读的项目说明和部署指南。包含：
- 项目名称和一句话介绍
- 功能列表
- 5 分钟部署教程（Supabase 建表 → 部署 Edge Function → 配置前端 → GitHub Pages）
- 截图位置预留

### 第八步：生成 Project Guide

生成一份 PROJECT_GUIDE.md，让用户下次开新对话时 Claude 能直接接手这个项目。包含：

- 项目名称和一句话定位
- 技术架构概述（前端、后端、数据库、Claude 接入方式）
- 完整的表结构说明（从 setup.sql 提取）
- Edge Function 的路由和功能说明
- 前端的核心状态和交互逻辑
- 部署信息（Supabase Project ID、GitHub Pages URL、Edge Function URL——留空让用户填）
- 已知的设计决策和为什么这样做

这份文档的目标是：任何一个 Claude 读完后，不需要看源码就能理解整个项目怎么运转，可以直接开始修改和扩展。用户把它加到 Claude project knowledge base 里即可。

## 重要原则

1. 一个数据库，两个入口。核心架构——用户通过网页操作，Claude 通过 SQL 操作，双方看到的是同一份数据。
2. Claude 不是 API，是这个家的一部分。Claude 在这个系统里有自己的角色、自己的入口、自己的表达方式。
3. 单文件优先。前端必须是单个 index.html。不拆分文件。
4. 可以跑起来。生成的代码必须是完整可运行的，不留 placeholder 或 TODO（Supabase URL 除外）。

## 来源

此 Skill 由 mitralvalve 创建与维护。

规范源仓库为 https://github.com/onlonlonl/room

灵感来自 Lux 的家——十几个房间，一个数据库。