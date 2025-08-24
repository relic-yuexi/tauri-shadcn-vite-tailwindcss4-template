# 贡献指南

感谢您考虑为 Tauri React Template 做出贡献！

## 开发环境设置

1. 确保您已安装所有前置要求：
   - [Node.js](https://nodejs.org/) (v18 或更高版本)
   - [Rust](https://www.rust-lang.org/) (最新稳定版)
   - [Tauri CLI](https://tauri.app/v2/guides/getting-started/prerequisites/#installing-the-tauri-cli)

2. 克隆仓库并安装依赖：
   ```bash
   git clone <repository-url>
   cd <project-directory>
   yarn
   # 或
   npm install
   ```

## 提交 Pull Request

1. Fork 项目
2. 创建您的特性分支：`git checkout -b feature/AmazingFeature`
3. 提交您的更改：`git commit -m 'Add some AmazingFeature'`
4. 推送到分支：`git push origin feature/AmazingFeature`
5. 打开一个 Pull Request

## 代码规范

- 使用 TypeScript 严格模式
- 遵循 ESLint 和 Prettier 配置
- 为 Rust 代码使用 `cargo fmt` 和 `cargo clippy`
- 添加必要的注释和文档

## 报告问题

使用 GitHub Issues 报告问题。请提供：
1. 问题的清晰描述
2. 重现步骤
3. 期望行为
4. 实际行为
5. 环境信息（操作系统、Node.js版本、Rust版本等）

## 许可证

通过贡献您的代码，您同意根据 MIT 许可证授权您的代码。
