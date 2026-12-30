# 介绍

SDD Starter Kit 是一个面向 AI 的结构化规范文档组织方式，提供一套可直接复用的规范模板，帮助您构建更符合您意图、更可靠的产品

> 本项目不是类似 `Superpowers` 或 `mattpocock/skills` 的 AI 工作流。而是解决在动手之前的工作，帮助您把将脑海中的产品构想转化为结构化、AI易读的规范文档。

## 特点

| 特点 | 解决的问题 |
|---|---|
| 结构化的产品概要 | 我的产品是什么？ |
| 基于 RBAC 的权限模型 | 我的产品有哪几种用户角色，他们各自有什么权限？ |
| 预先约定的页面模块描述规范 | 我的产品有哪些页面，页面结构是什么？ |
| 页面布局、组件及交互描述约定 | 我的产品每个页面长什么样子，用什么 UI，怎么与用户交互？ |

## 目录结构
```text
docs/
├── README.md
├── overview.md
│
├── pages/
│   ├── README.md
│   ├── app/
│   │   ├── index.md
│   │   ├── select.md
│   │   ├── statistics.md
│   │   └── profile.md
│   └── admin/
│       ├── README.md
│       ├── dashboard.md
│       ├── users.md
│       ├── decks.md
│       └── settings.md
│
└── domains/
    ├── README.md
    ├── user/
    │   └── domain-model.md
    ├── content/
    │   └── domain-model.md
    └── recitation/
        └── domain-model.md
```

## 使用方法

+ 根据您自己的项目构想，按照提供的模板修改`docs/`文件夹内的文件，使其贴合您的产品

+ 您可以自由地在`docs/`中添加您自己的文档，但尽量遵循已有的目录结构规范

+ 您仍可使用`Superpowers` 或 `mattpocock/skills`工作流，因为它们解决的是不同的问题，甚至可以相互配合

+ 开发时，`docs/`目录应该始终位于根目录下
