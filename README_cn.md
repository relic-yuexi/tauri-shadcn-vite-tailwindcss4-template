# Tauri v2 + React + TypeScript + Tailwind CSS 4 + shadcn 模板

这是一个现代化的桌面应用模板，结合了最新的 Tauri v2 框架、React 19、TypeScript、Tailwind CSS 4 和 shadcn UI 组件库，帮助您快速构建美观、高性能的跨平台桌面应用程序。

## 技术栈

- **前端框架**: React 19
- **语言**: TypeScript
- **构建工具**: Vite
- **UI 框架**: Tailwind CSS 4 + shadcn/ui
- **桌面应用框架**: Tauri v2
- **图标库**: Lucide React
- **样式工具**: class-variance-authority, clsx, tailwind-merge

## 项目结构

```
.
├── README.md                 # 项目说明
├── components.json           # shadcn/ui 配置
├── index.html                # HTML 模板
├── package.json              # 项目依赖和脚本
├── public/                   # 静态资源
├── src/                      # 前端源代码
│   ├── App.tsx              # 主应用组件
│   ├── App.css              # 全局样式
│   ├── main.tsx             # 应用入口
│   ├── components/          # 组件目录
│   │   └── ui/              # shadcn/ui 组件
│   └── assets/              # 资源文件
├── src-tauri/               # Tauri 后端源代码
│   ├── src/                 # Rust 源代码
│   │   ├── main.rs          # 主入口
│   │   └── lib.rs           # 库函数
│   ├── tauri.conf.json      # Tauri 配置
│   └── Cargo.toml          # Rust 依赖
└── vite.config.ts           # Vite 配置
```

## 安装和运行

### 前置要求

- [官方教程](https://tauri.app/start/)
- [Node.js](https://nodejs.org/) (v18 或更高版本)
- [Rust](https://www.rust-lang.org/) (最新稳定版)

### 安装依赖

```bash
# 克隆项目
git clone <repository-url>
cd <project-directory>

# 安装前端依赖
yarn install
# 或
npm install
```

### 开发模式

```bash
# 启动开发服务器
yarn tauri dev
# 或
npm run tauri dev
```

这将同时启动前端开发服务器和 Tauri 开发环境。

### 构建应用

```bash
# 构建前端
yarn tauri build
# 或
npm run tauri build

# 构建完整应用
yarn tauri build
# 或
npm run tauri build
```

## 功能特性

- 🎨 使用 Tailwind CSS 4 和 shadcn/ui 构建现代化 UI
- 🚀 基于 Tauri v2 构建轻量级、高性能桌面应用
- ⚡ 使用 Vite 实现快速热重载
- 📦 内置 TypeScript 支持
- 🎯 使用 shadcn/ui 组件库，包含可复用的 UI 组件
- 🌓 支持明暗主题切换
- 🖼️ 使用 Lucide React 图标库

## 自定义项目

### 更新应用信息

编辑 `src-tauri/tauri.conf.json` 文件来修改应用名称、版本和标识符。

### 添加新的 UI 组件

使用 shadcn/ui CLI 添加新组件:

```bash
npx shadcn-ui@canary add [component-name]
```

### 修改主题

编辑 `src/App.css` 文件中的 CSS 变量来自定义主题颜色。

## 许可证

[MIT License](LICENSE)

## 贡献

欢迎提交问题报告和功能请求！

## 致谢

- [Tauri](https://tauri.app/)
- [React](https://reactjs.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [shadcn/ui](https://ui.shadcn.com/)
- [Vite](https://vitejs.dev/)
