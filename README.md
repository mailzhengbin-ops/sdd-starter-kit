# 介绍

SDD Starter Kit 是一个面向 AI 的结构化规范文档组织方式，提供一套可直接复用的规范模板，帮助您构建更符合您意图、更可靠的产品

> 本项目不是类似 `Superpowers` 或 `mattpocock/skills` 的 AI 工作流。而是在 AI 开始编码之前，将脑海中的产品构想转化为结构化、便于 AI 理解的规范文档。

- 结构化的产品概要
- 基于RBAC的权限模型
- 预先约定的页面模块描述规范
- 页面布局、组件及交互描述约定

## 目录结构
```text
docs/
├── README.md
├── product/
│   ├── SPEC.md              
│   ├── overview.md
│   └── pages/
└── domain/
    ├── deck.md
    ├── RBAC.md
    └── recitation.md
```

## 使用方法

根据您自己的项目需求，修改`docs/`文件夹内的文件，使其贴合您的产品

开发时，`docs/`目录应该始终位于根目录下
