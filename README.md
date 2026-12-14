# my-docs

《开源软件开发》实验七项目：使用 MkDocs + Material 主题编写技术文档，
并通过 GitHub Actions 自动构建、部署到 GitHub Pages。

## 项目用途

- 使用 Markdown 编写课程技术文档（首页、关于、指南、API 参考）
- 使用 MkDocs 将 Markdown 构建为静态网站
- 使用 GitHub Actions 工作流自动构建并部署到 gh-pages 分支

## 目录结构

```text
my-docs/
├── docs/                     # Markdown 源文件
│   ├── index.md
│   ├── about.md
│   ├── guide.md
│   └── api.md
├── .github/workflows/
│   └── deploy.yml            # 自动部署工作流
├── mkdocs.yml                # 站点配置
└── README.md
```

## 本地预览与构建

```bash
python -m pip install mkdocs-material
mkdocs serve     # 本地预览 http://127.0.0.1:8000
mkdocs build     # 构建静态文件到 site 目录
```

## 网站地址

部署完成后访问：https://xbxbxbxbxbxbxb.github.io/my-docs/

## 分支说明

- `main`：保存 Markdown 源文件、`mkdocs.yml` 与工作流配置
- `gh-pages`：保存构建生成的 HTML/CSS/JS 静态文件，由工作流自动写入，不手动修改
