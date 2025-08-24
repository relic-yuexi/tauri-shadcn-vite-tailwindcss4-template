# Tauri v2 + React + TypeScript + Tailwind CSS 4 + shadcn Template

This is a modern desktop application template that combines the latest Tauri v2 framework, React 19, TypeScript, Tailwind CSS 4, and shadcn UI component library to help you quickly build beautiful, high-performance cross-platform desktop applications.

## Tech Stack

- **Frontend Framework**: React 19
- **Language**: TypeScript
- **Build Tool**: Vite
- **UI Framework**: Tailwind CSS 4 + shadcn/ui
- **Desktop App Framework**: Tauri v2
- **Icon Library**: Lucide React
- **Style Utilities**: class-variance-authority, clsx, tailwind-merge

## Project Structure

```
.
├── README.md                 # Project description
├── README_cn.md              # Project description (Chinese)
├── components.json           # shadcn/ui configuration
├── index.html                # HTML template
├── package.json              # Project dependencies and scripts
├── public/                   # Static assets
├── src/                      # Frontend source code
│   ├── App.tsx              # Main app component
│   ├── App.css              # Global styles
│   ├── main.tsx             # App entry point
│   ├── components/          # Components directory
│   │   └── ui/              # shadcn/ui components
│   └── assets/              # Asset files
├── src-tauri/               # Tauri backend source code
│   ├── src/                 # Rust source code
│   │   ├── main.rs          # Main entry
│   │   └── lib.rs           # Library functions
│   ├── tauri.conf.json      # Tauri configuration
│   └── Cargo.toml          # Rust dependencies
└── vite.config.ts           # Vite configuration
```

## Installation and Running

### Prerequisites

- [Official Tutorial](https://tauri.app/start/)
- [Node.js](https://nodejs.org/) (v18 or higher)
- [Rust](https://www.rust-lang.org/) (latest stable version)

### Install Dependencies

```bash
# Clone the project
git clone <repository-url>
cd <project-directory>

# Install frontend dependencies
yarn install
# or
npm install
```

### Development Mode

```bash
# Start development server
yarn tauri dev
# or
npm run tauri dev
```

This will start both the frontend development server and the Tauri development environment.

### Build the Application

```bash
# Build frontend
yarn tauri build
# or
npm run tauri build

# Build complete application
yarn tauri build
# or
npm run tauri build
```

## Features

- 🎨 Build modern UI with Tailwind CSS 4 and shadcn/ui
- 🚀 Build lightweight, high-performance desktop apps with Tauri v2
- ⚡ Fast hot reload with Vite
- 📦 Built-in TypeScript support
- 🎯 Use shadcn/ui component library with reusable UI components
- 🌓 Support for light/dark theme switching
- 🖼️ Use Lucide React icon library

## Customization

### Update App Information

Edit the `src-tauri/tauri.conf.json` file to modify the app name, version, and identifier.

### Add New UI Components

Use the shadcn/ui CLI to add new components:

```bash
npx shadcn-ui@canary add [component-name]
```

### Modify Theme

Edit the CSS variables in the `src/App.css` file to customize theme colors.

## License

[MIT License](LICENSE)

## Contributing

Issues and pull requests are welcome!

## Acknowledgments

- [Tauri](https://tauri.app/)
- [React](https://reactjs.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [shadcn/ui](https://ui.shadcn.com/)
- [Vite](https://vitejs.dev/)
