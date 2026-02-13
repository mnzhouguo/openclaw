# VSCode 启动指南

## 📐 架构说明

**重要**: Control UI 是构建后的静态资源，由 Gateway 服务直接提供，不需要单独的 UI 服务器。

- **Gateway 服务** (http://localhost:18789) 提供:
  - WebSocket API
  - Control UI 静态页面 (构建后的 `dist/control-ui/` 目录)
  - 其他 HTTP 端点

- **UI 开发** 两种模式:
  1. **生产模式**: 先 `pnpm ui:build` 构建 UI，然后启动 Gateway 访问
  2. **开发模式**: 使用 Vite 开发服务器 (http://localhost:5173) 进行开发

## 🚀 快速启动

### 方式 1: 使用调试面板 (F5)

1. 按 `F5` 或点击左侧 "运行和调试" 面板
2. 选择要启动的服务:

#### 可用配置:

- **`Gateway (推荐)`** - 启动 Gateway 后端服务 (包含 Control UI)
- **`Gateway (Dev Mode)`** - Gateway 开发模式
- **`Gateway (Verbose)`** - Gateway 详细日志模式
- **`Gateway (Force Port)`** - 强制释放端口后启动 Gateway
- **`构建 UI`** - 构建 Control UI 静态资源到 `dist/control-ui/`
- **`UI 开发服务器 (Vite)`** - 启动 Vite 开发服务器 (仅用于 UI 开发)
- **`TUI`** - 启动终端 UI 界面
- **`OpenClaw CLI`** - 标准 CLI 模式

### 方式 2: 使用命令行

```bash
# 1. 构建 UI (首次或修改后)
pnpm ui:build

# 2. 启动 Gateway (包含 UI)
pnpm start gateway

# 或者开发 UI 时使用 Vite 开发服务器
pnpm ui:dev
```

## 📊 服务端口

- **Gateway + UI**: http://localhost:18789 (推荐)
- **Vite 开发服务器**: http://localhost:5173 (仅 UI 开发)

## 🔧 日志配置

所有日志会输出到 VSCode 集成终端，可通过以下配置调整日志级别:

编辑 `openclaw.local.json`:
```json
{
  "logging": {
    "consoleLevel": "debug",  // silent | fatal | error | warn | info | debug | trace
    "consoleStyle": "pretty"   // pretty | compact | json
  }
}
```

## 💡 开发工作流

### Gateway 开发:
1. 修改 Gateway 代码
2. 重启 Gateway 服务 (按 `Ctrl+C` 然后 `F5`)

### UI 开发 (两种方式):

**方式 A - 使用 Gateway 提供的 UI (推荐用于测试)**:
1. 修改 `ui/` 目录下的代码
2. 运行 `pnpm ui:build` 构建
3. 重启 Gateway
4. 访问 http://localhost:18789

**方式 B - 使用 Vite 开发服务器 (推荐用于开发)**:
1. 启动 Vite 开发服务器 (按 `F5` 选择 "UI 开发服务器")
2. 修改代码自动热重载
3. 开发完成后构建 `pnpm ui:build`
4. 重启 Gateway 测试

## 🛑 停止服务

- 在集成终端中按 `Ctrl+C` 停止服务
- 或关闭集成终端面板

## 📝 重要提示

- **首次运行**: 需要先运行 `构建 UI` 才能在 Gateway 中看到 Control UI
- **UI 修改后**: 必须重新构建并重启 Gateway 才能看到更改
- **开发时推荐**: 使用 Vite 开发服务器进行 UI 开发，支持热重载
