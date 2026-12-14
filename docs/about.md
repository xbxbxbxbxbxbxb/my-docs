# 关于本项目

本项目使用 MkDocs 生成技术文档，并通过 GitHub Actions 自动部署到 GitHub Pages。

本网站用于记录开源软件开发课程实验过程和个人学习成果。项目的源文件使用 Markdown 编写，
保存在仓库的 main 分支；构建生成的 HTML、CSS 和 JavaScript 文件由工作流推送到 gh-pages 分支，
再由 GitHub Pages 对外提供访问。

## 项目结构

```text
my-docs/
├── docs/
│   ├── index.md
│   ├── about.md
│   ├── guide.md
│   └── api.md
├── .github/
│   └── workflows/
│       └── deploy.yml
├── mkdocs.yml
└── README.md
```

## 个人信息

- 班级：计算机科学与技术24计科8班
- 姓名：谢斌
- 学号：202403050812
