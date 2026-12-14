# 使用指南

本页面说明从编写文档到网站上线的完整流程。

## 操作步骤

1. 使用Markdown编写文档内容
2. 将代码推送到GitHub的main分支
3. GitHub Actions自动安装MkDocs并构建静态文件
4. 构建结果自动部署到gh-pages分支
5. 通过GitHub Pages访问部署后的网站

## 本地预览

在项目根目录执行以下命令可以启动本地预览服务器：

```bash
python -m pip install mkdocs-material
mkdocs serve
```

浏览器访问 `http://127.0.0.1:8000` 即可预览网站。

## 本地构建

```bash
mkdocs build
```

构建结果输出到 `site` 目录，`site` 目录中的文件就是部署到 gh-pages 分支的内容。

## 触发自动部署

修改 `docs` 目录中的任意文档或 `mkdocs.yml` 后推送到 main 分支即可触发部署：

```bash
git add .
git commit -m "更新文档"
git push
```

## 个人信息

- 班级：计算机科学与技术24计科8班
- 姓名：谢斌
- 学号：202403050812
