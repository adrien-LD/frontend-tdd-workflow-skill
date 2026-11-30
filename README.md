# frontend-tdd-workflow

一套面向 Web 前端的标准 TDD + 一次方案确认后全自动执行 + 自动化视觉验收（Playwright / egolite）Agent Skill。

## 目录结构

```text
.
├── README.md
└── skills/
    └── frontend-tdd-workflow/
        ├── SKILL.md
        └── references/
            └── templates.md   # 01/02/03 文档模板
```

## 安装方式（支持 npx）

其他人可以直接通过 `npx skills` 一键安装：

```bash
npx skills add adrien-LD/frontend-tdd-workflow-skill
```

也可以指定只安装当前 skill：

```bash
npx skills add adrien-LD/frontend-tdd-workflow-skill --skill frontend-tdd-workflow
```

本地测试安装：

```bash
npx skills add ./frontend-tdd-workflow-skill
```

## 触发方式

本 Skill 为**显式触发**，在对话中直接点名即可启动：

- `使用 frontend-tdd-workflow，帮我开发 xxx 功能`
- `按标准流程开发：xxx`
- `用开发流实现 xxx`

## 流程一览

1. **探查项目 + 方案对齐** —— 唯一需要你确认的一步（同时一次性确认依赖安装等授权）
2. 之后全自动：写测试（确认红灯）→ 写代码（变绿）→ 自动视觉验收与修复（同一问题最多 3 次）→ 生成带截图的测试报告
3. 只有碰到未授权的危险操作、需求本身冲突、环境彻底起不来时才会停下来问你
