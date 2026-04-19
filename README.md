<div align="center">

# check-deadlines

[![Claude Code](https://img.shields.io/badge/Claude_Code-Slash_Command-6B4FBB?style=flat-square&logo=anthropic&logoColor=white)]()
[![MCP](https://img.shields.io/badge/MCP-canvas--ed--mcp-009688?style=flat-square)](https://github.com/r1ckyIn/canvas-ed-mcp)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

**A Claude Code slash command that automatically checks university deadlines across Canvas LMS and Ed Discussion, cross-validates data, and updates an Obsidian dashboard.**

[English](#english) | [中文](#中文)

</div>

---

## English

## Demo

![Demo](demo.gif)

To regenerate: `vhs demo.tape`

### Overview

`/check-deadlines` is a Claude Code slash command (skill) that performs automated multi-source deadline investigation for university students. It queries Canvas LMS, Ed Discussion, Ed Lessons, and Unit Outlines in parallel, cross-validates dates across sources, and updates a structured Obsidian dashboard.

### What It Does

1. **Parallel Data Collection** — Fetches assignments, calendar events, announcements, discussion threads, and lesson due dates simultaneously across all enrolled courses
2. **Cross-Validation** — Compares deadlines from Canvas, Ed, and Unit Outlines. Each deadline gets a confidence rating (Confirmed / Likely / Uncertain)
3. **Deep Content Read** — For assignments due within 14 days, reads the full spec and top Ed Discussion threads to extract key requirements
4. **Dashboard Update** — Writes verified deadlines to an Obsidian markdown file with proper formatting (callouts, checkboxes, tables, wiki-links)
5. **Summary Report** — Returns a concise report with new/changed/upcoming deadlines and warnings

### Prerequisites

- [Claude Code](https://claude.com/claude-code) CLI installed
- [canvas-ed-mcp](https://github.com/r1ckyIn/canvas-ed-mcp) MCP server configured
- Canvas LMS API token
- Ed Discussion API token
- (Optional) Obsidian vault for dashboard output

### Installation

1. Copy `check-deadlines.md` to your Claude Code commands directory:

```bash
cp check-deadlines.md ~/.claude/commands/
```

2. Edit the file to configure your courses:
   - Update the **Course Mapping** table with your Canvas and Ed course IDs
   - Set the **Dashboard file path** to your Obsidian vault location
   - Update the **Semester Week Structure** for your university calendar

3. Use it in Claude Code:

```
/check-deadlines
```

### How It Works

```
/check-deadlines
    │
    ├── Canvas LMS API (via canvas-ed-mcp)
    │   ├── list_courses → active enrollments
    │   ├── list_calendar → assignment events (with context_codes)
    │   ├── list_assignments → due dates + submission status
    │   ├── list_announcements → deadline changes
    │   └── get_unit_outline_url + fetch_unit_outline → assessment weights
    │
    ├── Ed Discussion API (via canvas-ed-mcp)
    │   ├── list_courses → Ed course IDs (year/session filter)
    │   ├── list_threads → assignment-related posts
    │   └── list_lessons → lesson due dates
    │
    ├── Cross-Verification
    │   └── verify_assessment_coverage → Canvas vs Unit Outline match
    │
    └── Output
        ├── Obsidian Dashboard (markdown file update)
        └── Summary report (terminal)
```

### Customization

The skill is designed to be adapted to any university that uses Canvas LMS and Ed Discussion. Key customization points:

| Section | What to Change |
|---------|---------------|
| Course Mapping | Your Canvas/Ed course IDs |
| Dashboard Path | Your Obsidian vault path |
| Week Structure | Your semester calendar dates |
| Phase 2 threshold | Days before deadline for deep read (default: 14) |

### Why Story

`check-deadlines` exists because USyd's Canvas LMS and Ed Discussion expose deadline data separately, and I kept missing submissions when assignments straddled platforms. This tool aggregates both sources through an MCP server (`canvas-ed-mcp`) and Claude Code's CLI surface, so a single `/check-deadlines` invocation surfaces everything due — with cross-source confidence ratings and a dashboard write-back. Built to scratch my own itch; the AI-augmented workflow angle is that aggregation logic lives in Claude's reasoning loop, not in hard-coded glue code.

---

## 中文

### 项目概述

`/check-deadlines` 是一个 Claude Code 斜杠命令（skill），自动从多个来源调查大学课程截止日期。并行查询 Canvas LMS、Ed Discussion、Ed Lessons 和 Unit Outline，交叉验证日期数据，更新 Obsidian 仪表盘。

### 功能特点

1. **并行数据采集** — 同时获取所有课程的作业、日历事件、公告、讨论帖和课程截止日期
2. **交叉验证** — 比对 Canvas、Ed 和 Unit Outline 的截止日期，每个 deadline 标注置信度（✅已确认 / 🟡可能 / ❓不确定）
3. **深度内容读取** — 对 14 天内到期的作业，读取完整规格说明和热门讨论帖
4. **仪表盘更新** — 将验证后的截止日期写入 Obsidian markdown 文件
5. **摘要报告** — 返回简洁报告，含新增/变更/即将到期的截止日期和警告

### 安装

1. 将 `check-deadlines.md` 复制到 Claude Code commands 目录：

```bash
cp check-deadlines.md ~/.claude/commands/
```

2. 编辑文件，配置你的课程信息：
   - 更新 **Course Mapping** 表格（Canvas 和 Ed 课程 ID）
   - 设置 **Dashboard 文件路径**
   - 更新 **学期周次结构**

3. 在 Claude Code 中使用：

```
/check-deadlines
```

### 依赖

- [canvas-ed-mcp](https://github.com/r1ckyIn/canvas-ed-mcp) — Canvas LMS + Ed Discussion MCP 服务器
- Canvas API Token（从 Canvas 设置页获取）
- Ed API Token（从浏览器开发者工具获取）

---

## License

MIT License

## Author

**Ricky** - CS Student @ University of Sydney

[![GitHub](https://img.shields.io/badge/GitHub-r1ckyIn-181717?style=flat-square&logo=github)](https://github.com/r1ckyIn)

## Related

- [canvas-ed-mcp](https://github.com/r1ckyIn/canvas-ed-mcp) — The MCP server this skill depends on
- [UniBoard](https://github.com/r1ckyIn/UniBoard) — GPA maximization dashboard (uses the same MCP tools)
