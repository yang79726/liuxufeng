# 刘旭峰个人主页 | Xufeng Liu's Personal Website

[![CI](https://github.com/yang79726/liuxufeng/actions/workflows/node.js.yml/badge.svg?branch=main)](https://github.com/yang79726/liuxufeng/actions/workflows/node.js.yml)
[![Deploy to GitHub Pages](https://github.com/yang79726/liuxufeng/actions/workflows/github-pages.yml/badge.svg)](https://github.com/yang79726/liuxufeng/actions/workflows/github-pages.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

这是刘旭峰（Xufeng Liu，兰州大学地理信息科学专业 / 辅修通信工程）的个人学术与项目展示主页，基于 Next.js 16、React 19、TypeScript 与 Tailwind CSS v4 构建，并自动静态导出部署至 GitHub Pages。

🔗 **在线访问**：[https://yang79726.github.io/liuxufeng/](https://yang79726.github.io/liuxufeng/)

## 网站内容模块

- **About（关于我）**：教育背景、跨学科理解（遥感与通信信号交叉思考）与荣誉奖项
- **Projects（项目展示）**：代表性科研与工程项目（MoneyLens 财务分析助手、张掖绿洲 LST 遥感监测大屏、滤后水浊度可解释预测框架、重庆热岛时空分析等）
- **Resume（个人简历）**：教育经历、科研实践、技能栈与核心课程
- **Writing（文章随笔）**：Markdown 笔记与 RSS 订阅支持
- **Stats & Contact（统计与联系）**：站点统计与 GitHub / 邮箱联系方式

## 技术栈

- **框架与语言**：Next.js 16（静态导出）、React 19、TypeScript 5
- **样式与排版**：Tailwind CSS v4
- **代码规范与测试**：Biome、Prettier、Vitest、React Testing Library
- **部署**：GitHub Actions 自动构建并部署至 GitHub Pages

## 本地开发与验证

```bash
npm ci
npm run dev          # 启动本地开发服务器
npm run type-check   # TypeScript 类型检查
npm run lint         # Biome 代码规范检查
npm run format:check # 格式检查
npm test             # 运行 Vitest 单元测试
npm run build        # 静态导出生产构建 (输出至 out/)
```

## 开源与致谢

- 本项目基于 MIT 协议开源，见 [LICENSE](./LICENSE)。
- 站点模板改造自 [mldangelo/personal-site](https://github.com/mldangelo/personal-site)。
