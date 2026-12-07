# 从零构建 VS Code 类应用 · 架构指导手册

> 基于本仓库（`code-oss-dev` 1.148.0，MIT，pnpm 12.16.0，Electron 43.8.10，TypeScript，`type: module`）逆向整理。

## 本手册结构

| 文件 | 内容 |
| --- | --- |
| `README.md` | 仓库速览、架构解剖、实施路线图 |
| `02-foundation.md` | 地基代码：生命周期 / 事件 / DI / URI / 布局 / 贡献点 |
| `03-extension-and-delivery.md` | 扩展宿主 RPC、构建交付、性能红线、陷阱、选型 |

---

## 1. 仓库速览

一套源码同时产出三种形态：

| 形态 | 入口 | 说明 |
| --- | --- | --- |
| 桌面应用 | `src/vs/code/electron-main/` + renderer 内的 `vs/workbench` | 主进程负责窗口、菜单、生命周期 |
| Web 应用 | 浏览器中的 workbench | 扩展宿主跑在 Web Worker |
| 远程开发 | `src/vs/server/`（vscode-server） | 前端只渲染，能力全在远端 |

常用校验命令：

```bash
pnpm run valid-layers-check        # 校验分层依赖
pnpm run typecheck-client          # 主源码类型检查
pnpm run build-fast --client-only  # 冷启动可用的增量构建，不启动 watcher
pnpm run hygiene                   # 仓库整洁度检查
```

---

## 2. 架构解剖

### 2.1 四层单向依赖

```
base       纯工具：事件、生命周期、URI、异步、JSON、路径、平台判断
  ↓
platform   服务层 + 依赖注入：files / commands / configuration / keybinding / storage / telemetry
  ↓
editor     编辑器内核：TextModel（piece table）、View、Tokenization、Language Client
  ↓
workbench  工作台：布局（Part / Grid）、contrib/* 功能、api/* 扩展宿主与 API
```

依赖只能自上而下。这是项目能长期维护的第一原则。

### 2.2 真正的骨架是四件事

功能模块可替换可删除，但这四样不能：

1. **依赖注入**：`createDecorator` + `InstantiationService` + `ServiceCollection`
2. **事件系统**：`Emitter` / `Event`，含重入队列语义
3. **生命周期**：`IDisposable` / `DisposableStore` / `toDisposable`
4. **贡献点注册表**：`Registry.as<T>()` + 各类 `*Registry`

本仓库未使用 React / Vue，DOM 组件体系为自研——这是性能与可预测性的取舍，不是技术债。

### 2.3 进程模型

```
┌──────────────┐
│  main 进程    │  窗口、菜单、生命周期、单例锁、更新
└──────┬───────┘
       │
┌──────▼───────┐   ┌──────────────┐   ┌──────────────┐
│  renderer    │   │ extension    │   │  pty host    │
│  (workbench) │◄─►│ host         │   │  (终端)      │
│  仅做 UI     │   │ 独立进程/    │   └──────────────┘
└──────┬───────┘   │ Web Worker   │   ┌──────────────┐
       │           └──────────────┘   │ shared proc. │
       └─────────────────────────────►│ watcher/file │
                                        └──────────────┘
```

铁律：**renderer 只做 UI**。文件读写、终端、Git、搜索全部通过 RPC 下发；扩展宿主必须独立，第三方代码崩溃不能带走 UI。

---

## 3. 实施路线图（M0–M7）

| 里程碑 | 交付物 | 验收标准（可点着玩） | 人周 |
| --- | --- | --- | --- |
| M0 | DI / Event / Disposable / URI | 单测全绿；dispose 后无残留监听 | 2 |
| M1 | 窗口 + 五 Part 布局 + 拖拽 + ViewState | 关掉重开布局像素级一致 | 2 |
| M2 | 命令 + 快捷键 + 菜单 + `when` 上下文键 | 任意功能可从命令面板触发 | 2 |
| M3 | 文件系统 + 编辑区（Monaco）+ 标签页 | 打开文件夹→编辑→保存→脏标记→撤销全链路 | 3 |
| M4 | 终端（node-pty + xterm.js） | 分屏、resize、kill 干净 | 2 |
| M5 | 搜索（ripgrep）+ 配置系统 | 大仓库搜索不卡 UI | 2 |
| M6 | 扩展宿主 + 10 个核心 API | hello 扩展能跑；宿主崩溃 UI 存活 | 6 |
| M7 | SCM / LSP / Debug | 打开真实项目可日常开发 | 6 |

**合计约 3 人 × 4 个月**得到「可用」。与本仓库完整度的差额几乎全在生态侧。

### 各阶段关键动作

**M1 · 能启动的空壳**

1. 先定死进程模型——这一步后期改不动。
2. 写 `lifecycle.ts` / `event.ts` / `uri.ts` / `instantiation.ts`（约 500 行）。**不要先写业务代码。**
3. 抽象 `Part`，用 `SplitView` + `Grid` 组合布局，布局状态可序列化。
4. 命令 + 快捷键 + 上下文键必须早于任何功能落地。

**M2 · 能编辑**

5. 不要自研编辑器内核，直接用 `monaco-editor`。若确需自研，最小集合：piece table → 视图行与虚拟滚动 → ViewModel 与 Decorations → TextMate 分词（`vscode-textmate` + Oniguruma）→ 折叠 / 查找 / 多光标。这一块单独就是数十人年。
6. 文件系统抽象：`URI` + `IFileService` + `FileSystemProvider`（按 scheme 注册）+ `@parcel/watcher`。做好后「远程 / 虚拟文件」只是加 provider。
7. 配置与持久化：settings 三层合并（默认 / 用户 / 工作区）、`IStorageService`、主题（color token → CSS 变量）。

**M3 · 能扩展**（护城河）

8. 扩展宿主 = 独立进程 + 双向 RPC，详见 `03-extension-and-delivery.md`。

**M4 · 能开发**（按需，各 2–4 周）

9. 终端：`node-pty` + `xterm.js` + 独立 pty host。
10. 搜索：`ripgrep` 子进程 + 流式结果 + 虚拟列表。
11. LSP / DAP：语言客户端走 JSON-RPC，调试走 Debug Adapter Protocol。
12. SCM：包装 `git` CLI，不链接 libgit2。

**M5 · 能交付**

Web 版 / 远程 server / 自动更新 / 代码签名 / 遥测 / i18n / 无障碍。其中 i18n 与无障碍必须第一天开始。
