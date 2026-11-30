# frontend-tdd-workflow

一套面向 Web 前端的标准 TDD + 人工门禁 + 自动化视觉验收（Playwright / egolite）Agent Skill。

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

将本仓库推送到 GitHub 后，其他人可以直接通过 `npx skills` 一键安装：

```bash
npx skills add <your-github-username>/<your-repo-name>
```

也可以指定只安装当前 skill：

```bash
npx skills add <your-github-username>/<your-repo-name> --skill frontend-tdd-workflow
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
