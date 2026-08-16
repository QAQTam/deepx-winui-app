# deepx-winui-app

DeepX 的 **Windows 桌面层仓库**：原生 WinUI3 壳（windows-reactor，无 WebView）+ 原生安装器 + 统一更新器。

后端（daemon / agent / 协议 / 工具执行）位于独立仓库 **`../DeepX`**（Rust 后端 monorepo）。本仓库通过 `path` 依赖直接消费后端的公共 SDK：

- `deepx-client`（Ringing V1 HTTP/SSE 客户端 SDK）
- `deepx-update` / `deepx-types`（更新引擎，供 installer/updater）

> 本地开发依赖两个仓库同级：`F:\deepx-winui-app` 与 `F:\DeepX`。
> 发布前可将 path 依赖切换为 git rev（与 windows-reactor fork 的发布流程一致）。

## 结构

```text
deepx-winui-app/
├── apps/
│   ├── winui/             # WinUI3 原生桌面壳（Rust + windows-reactor）
│   ├── installer/         # 原生 Windows 安装器（egui）
│   └── updater/           # 统一更新、维护和卸载程序
├── crates/
│   ├── deepx-fluent/      # Windows 11 Fluent 视觉原语
│   ├── markdown-core/     # ChatView markdown 渲染核心（纯 Rust）
│   ├── markdown-winui/    # AST → windows-reactor 富文本模型
│   └── deepx-app-notifications/  # Windows App SDK 通知绑定
├── scripts/               # 构建与版本同步脚本
├── justfile               # 统一构建入口
└── version.txt            # 桌面层单一版本号源
```

## 构建

```powershell
# 后端 sidecar（在后端仓库构建 daemon + workspace）
just build-daemon

# WinUI3 壳
just build-winui

# 组装壳运行目录（含 daemon sidecar）
just package-winui-desktop

# 完整安装包
just winui-package
```

## 与后端仓库的边界

- **本仓库**：WinUI 壳、渲染、通知、安装器、更新器、打包脚本。
- **后端仓库（DeepX）**：daemon、agent loop、Ringing V1 协议、SDK、工具执行、配置/会话/存储。
- 两边版本号各自维护，但必须一致：后端 `deepx-backend.lock.json` 是 sidecar 打包的版本锁，`prepare-daemon.ps1 -BackendRoot ../DeepX` 会校验一致后才复制 daemon/workspace。
- `scripts/dev-downstream.ps1`：windows-rs fork 的本地 path ↔ git rev 切换（仅本仓库 3 个 manifest）。

## License

MIT（与 DeepX 一致）。
