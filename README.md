# 学习工作台

个人学习管理 Web 应用。把课程表、任务、竞赛报名、长期目标、知识积累、每周复盘收在一个页面体系里，
再用「阶段 → 阶段目标 → 任务」把长期方向和每天要做的事连起来。

- 技术栈：React 19 + TypeScript + Vite 8
- 无 UI 库、无路由库、无状态管理库，全部手写
- 数据默认存在浏览器 localStorage（键名前缀 `workbench.`），可选同步码跨设备
- 后端只用 Supabase 三样能力：同步表、附件桶、行业动态表

## 本地运行

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # 类型检查 + 打包，产物在 dist/
npm run preview  # 预览打包结果
```

Supabase 用的是可公开的 publishable key，已在源码里，不需要额外配置环境变量。

## 目录

```
src/
  App.tsx          路由与全局状态
  pages/           首页 / 计划 / 目标 / 知识库 / 复盘 / 设置 / 科目
  components/      卡片、面板、列表等 29 个组件
  lib/             25 个模块：数据模型、纯函数、存储、云同步
  index.css        全部样式
```
