
# 八猪采集器 - 前端系统

![Vue](https://img.shields.io/badge/Vue-3.2%2B-green)
![TypeScript](https://img.shields.io/badge/TypeScript-4.x-blue)
![Vite](https://img.shields.io/badge/Vite-4.x-orange)
![License](https://img.shields.io/badge/License-MIT-red)

## 📋 项目简介

八猪采集器前端系统是基于Vue 3 + TypeScript + Vite构建的现代化Web管理界面，提供友好的用户交互和强大的数据可视化功能。

## ✨ 核心特性

- 🎨 **现代化UI**: Element Plus + 自定义主题
- 📱 **响应式设计**: 完美适配桌面和移动端
- 🔒 **权限控制**: 细粒度的RBAC权限管理
- 📊 **数据可视化**: ECharts图表和Dashboard
- 🌐 **国际化**: 支持多语言切换
- 🚀 **性能优化**: 按需加载、代码分割、缓存策略
- 🛡️ **安全增强**: XSS防护、CSRF防护、请求加密
- 🔧 **开发体验**: TypeScript支持、热重载、调试工具

## 🏗️ 技术架构
─────────────────────────────────────────────────────────┐
│ 视图层 │
├─────────────────────────────────────────────────────────┤
│ Dashboard │ 任务管理 │ 数据管理 │ 系统管理 │ 用户中心 │
└────────────────────────┬────────────────────────────────┘
│
┌─────────────────────────────────────────────────────────┐
│ 组件层 │
├─────────────────────────────────────────────────────────┤
│ 布局组件 │ 表单组件 │ 表格组件 │ 图表组件 │ 业务组件 │
└────────────────────────┬────────────────────────────────┘
│
┌─────────────────────────────────────────────────────────┐
│ 状态层 │
├─────────────────────────────────────────────────────────┤
│ Pinia Store │ 路由状态 │ 用户状态 │ 系统状态 │ 任务状态 │
└────────────────────────┬────────────────────────────────┘
│
┌─────────────────────────────────────────────────────────┐
│ 服务层 │
├─────────────────────────────────────────────────────────┤
│ API服务 │ 工具函数 │ 权限服务 │ 配置服务 │ 存储服务 │
└────────────────────────┬────────────────────────────────┘
│
┌─────────────────────────────────────────────────────────┐
│ 基础层 │
├─────────────────────────────────────────────────────────┤
│ Vue 3 │ TypeScript │ Vite │ 路由 │ UI框架 │
└─────────────────────────────────────────────────────────┘


## 📁 目录结构
8zhu_collector_front/
├── public/ # 静态资源
│ ├── favicon.ico # 网站图标
│ ├── logo.png # Logo
│ └── robots.txt # 搜索引擎规则
├── src/ # 源代码目录
│ ├── api/ # API接口
│ │ ├── index.ts # API入口
│ │ ├── request.ts # 请求封装
│ │ └── modules/ # 模块API
│ │ ├── auth.ts # 认证API
│ │ ├── user.ts # 用户API
│ │ ├── task.ts # 任务API
│ │ ├── data.ts # 数据API
│ │ └── system.ts # 系统API
│ ├── assets/ # 资源文件
│ │ ├── styles/ # 样式文件
│ │ │ ├── index.scss # 全局样式
│ │ │ ├── variables.scss # 样式变量
│ │ │ ├── mixins.scss # 样式混合
│ │ │ └── element-ui.scss # Element Plus样式
│ │ ├── images/ # 图片资源
│ │ │ ├── icons/ # 图标
│ │ │ └── illustrations/ # 插画
│ │ └── fonts/ # 字体文件
│ ├── components/ # 公共组件
│ │ ├── common/ # 通用组件
│ │ │ ├── SvgIcon.vue # SVG图标组件
│ │ │ ├── PageHeader.vue # 页面头部
│ │ │ ├── SearchBar.vue # 搜索栏
│ │ │ └── DataTable.vue # 数据表格
│ │ ├── layout/ # 布局组件
│ │ │ ├── AppLayout.vue # 应用布局
│ │ │ ├── Sidebar.vue # 侧边栏
│ │ │ ├── Navbar.vue # 导航栏
│ │ │ └── Footer.vue # 页脚
│ │ └── business/ # 业务组件
│ │ ├── task/ # 任务相关组件
│ │ ├── data/ # 数据相关组件
│ │ └── monitor/ # 监控相关组件
│ ├── views/ # 页面视图
│ │ ├── dashboard/ # 仪表盘
│ │ │ ├── index.vue # 仪表盘主页
│ │ │ └── components/ # 仪表盘组件
│ │ ├── task/ # 任务管理
│ │ │ ├── index.vue # 任务列表
│ │ │ ├── create.vue # 创建任务
│ │ │ ├── detail.vue # 任务详情
│ │ │ └── components/ # 任务组件
│ │ ├── data/ # 数据管理
│ │ │ ├── index.vue # 数据列表
│ │ │ ├── preview.vue # 数据预览
│ │ │ └── export.vue # 数据导出
│ │ ├── system/ # 系统管理
│ │ │ ├── user.vue # 用户管理
│ │ │ ├── role.vue # 角色管理
│ │ │ ├── menu.vue # 菜单管理
│ │ │ └── log.vue # 日志管理
│ │ ├── user/ # 用户中心
│ │ │ ├── profile.vue # 个人资料
│ │ │ ├── settings.vue # 系统设置
│ │ │ └── security.vue # 安全设置
│ │ ├── login/ # 登录页面
│ │ │ └── index.vue # 登录页
│ │ └── error/ # 错误页面
│ │ ├── 404.vue # 404页面
│ │ └── 500.vue # 500页面
│ ├── router/ # 路由配置
│ │ ├── index.ts # 路由入口
│ │ ├── routes.ts # 路由定义
│ │ ├── guard.ts # 路由守卫
│ │ └── permission.ts # 权限控制
│ ├── store/ # 状态管理
│ │ ├── index.ts # Store入口
│ │ └── modules/ # 模块Store
│ │ ├── user.ts # 用户状态
│ │ ├── task.ts # 任务状态
│ │ ├── app.ts # 应用状态
│ │ └── permission.ts # 权限状态
│ ├── utils/ # 工具函数
│ │ ├── index.ts # 工具入口
│ │ ├── auth.ts # 认证工具
│ │ ├── validate.ts # 验证工具
│ │ ├── request.ts # 请求工具
│ │ ├── storage.ts # 存储工具
│ │ ├── date.ts # 日期工具
│ │ └── export.ts # 导出工具
│ ├── plugins/ # 插件
│ │ ├── index.ts # 插件入口
│ │ ├── element-plus.ts # Element Plus插件
│ │ ├── echarts.ts # ECharts插件
│ │ └── directives.ts # 自定义指令
│ ├── locales/ # 国际化
│ │ ├── index.ts # 国际化入口
│ │ ├── zh-CN.ts # 中文语言包
│ │ └── en-US.ts # 英文语言包
│ ├── types/ # TypeScript类型定义
│ │ ├── api.ts # API类型
│ │ ├── store.ts # Store类型
│ │ ├── router.ts # 路由类型
│ │ └── components.ts # 组件类型
│ ├── App.vue # 根组件
│ └── main.ts # 入口文件
├── tests/ # 测试目录
│ ├── unit/ # 单元测试
│ ├── e2e/ # 端到端测试
│ └── mocks/ # Mock数据
├── docs/ # 文档目录
│ ├── api.md # API文档
│ ├── guide.md # 开发指南
│ └── deploy.md # 部署文档
├── config/ # 配置文件
│ ├── vite.config.ts # Vite配置
│ ├── tsconfig.json # TypeScript配置
│ ├── .eslintrc.js # ESLint配置
│ └── .prettierrc.js # Prettier配置
├── scripts/ # 脚本目录
│ ├── build.js # 构建脚本
│ ├── deploy.js # 部署脚本
│ └── analyze.js # 分析脚本
├── .env.development # 开发环境变量
├── .env.production # 生产环境变量
├── .env.staging # 预发环境变量
├── package.json # 项目配置
├── package-lock.json # 依赖锁文件
├── index.html # HTML模板
├── README.md # 本文档
└── CHANGELOG.md # 变更日志


## 🚀 快速开始

### 环境要求

- Node.js 16+
- npm 8+ 或 yarn 1.22+
- Git

### 安装部署

#### 1. 开发环境

```bash
# 克隆项目
git clone https://github.com/guoyunch/8zhu_collector.git
cd 8zhu_collector_front

# 安装依赖
npm install
# 或使用yarn
yarn install

# 复制环境变量
cp .env.development.example .env.development

# 启动开发服务器
npm run dev
# 或使用yarn
yarn dev

# 访问地址: http://localhost:5173