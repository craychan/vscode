# 扩展宿主、交付与工程纪律

## 1. 扩展宿主与 RPC

### 1.1 消息拓扑

```
main 进程                       extension host 进程
──────────────────────────      ────────────────────────────
MainContext（主线程实现）   ←→   ExtHostContext（扩展调用 vscode.*）
workbench 的各类 service     ←→   ExtHostXXXShape
```

### 1.2 协议定义

```typescript
export type Message =
	| { type: 'req'; id: number; rpcId: number; method: string; args: any[] }
	| { type: 'res'; id: number; value: any; error?: any }
	| { type: 'evt'; rpcId: number; name: string; args: any[] };

export interface IMessagePassingProtocol {
	send(message: unknown): void;
	onMessage: Event<unknown>;
}

export class RPCProtocol {
	getProxy<T>(id: ProxyIdentifier<T>): T;
	set<T>(id: ProxyIdentifier<T>, impl: T): void;
}
```

### 1.3 六个必须提前定的决策

1. **API 版本兼容**：宿主内 `vscode` 模块由产品侧注入，扩展只 `require('vscode')`。既有 API 永不删除，只标 deprecated。
2. **惰性激活**：`activationEvents` 命中后才 `activate()`；扩展宿主按 workspace 复用进程。
3. **崩溃隔离**：宿主崩溃 = 重启进程 + 重放激活 + 提示用户；绝不让宿主崩溃带走 UI。
4. **Web 兼容**：宿主跑在 Web Worker，传输层换成 `MessageChannel`，其余代码零改动——这正是传输层必须抽象为 `IMessagePassingProtocol` 的原因。
5. **序列化约束**：跨进程只传可结构化克隆的值；`URI`、`Ref` 等需显式包装（如 `{ type: 'URI', value }`）；日期与正则必须显式编解码。
6. **超时与取消**：每个请求都带 `CancellationToken`，宿主侧映射到扩展的 `token`。**没有超时的 RPC 就是 bug。**

---

## 2. 构建与交付流水线

```
类型检查 ──  tsc --noEmit（不进入产物）
打包     ──  rspack 打包 renderer / workbench
         ──  esbuild 打包 extension host
         ──  asar 封装
签名     ──  Windows signtool / macOS notarytool
安装包   ──  Inno Setup / dmg / deb / snap
更新     ──  差分 patch + 更新服务器
```

三件「后期补会很痛」的事：

| 事项 | 为什么不能拖 |
| --- | --- |
| **i18n（`vs/nls`）** | 事后补 = 翻遍十万行字符串逐个加 `localize` |
| **遥测 / 崩溃上报** | 首批用户出问题时你什么都看不到 |
| **无障碍（ARIA / 键盘导航）** | UI 组件体系一旦成型，回头改成本翻倍 |

---

## 3. 性能红线与工程纪律

1. **列表与树必须虚拟化**：只渲染可见行 ± 5，其余不建 DOM。
2. **文件操作永不阻塞主线程**：renderer 内没有同步 fs，全部走 RPC。
3. **输入路径零同步 IO**：按键处理中出现 `fs.statSync` 就是卡顿源头。
4. **CSS 作用域限定**：每个 Part 一个 root class，禁止全局选择器。
5. **配置变更批处理**：settings 变化合并到一次 `requestAnimationFrame` 内生效。
6. **启动分片**：首屏只加载 `base` + workbench 骨架，contrib 按需 `import()`。
7. **任何监听都有归属**：`DisposableStore` 是唯一入口，review 时专看 `store.add()`。
8. **事件不驱动控制流**：组件间用直接方法调用或服务交互，事件只广播状态变更。
9. **服务依赖只在构造函数声明**：见 `02-foundation.md` 第 3 节两条红线。

---

## 4. 常见陷阱

| 陷阱 | 后果 | 正确做法 |
| --- | --- | --- |
| 先做扩展系统再做功能 | 抽象脱离实际，返工 | 先让几个内部 contribution 跑通，再把同一套注册表暴露给扩展 |
| 自研文本编辑器 | 大文件、软换行、多光标、增量着色各吃掉数月 | 直接用 `monaco-editor` |
| 字符串路径 + 全局单例 service | 十万行后必须重构 | `URI` + 构造函数注入 |
| 后期补 i18n / 无障碍 / 遥测 | 存量改造数万行 | 第一天就上 |
| Electron 安全配置缺失 | 安全事故 | `contextIsolation: true`、`sandbox`、webview 隔离、扩展宿主不信任任何输入 |
| 无超时的 RPC | 宿主卡死拖垮 UI | 每请求带 `CancellationToken` + 超时 |

---

## 5. 三条捷径与选型建议

1. **尽快有产品**：直接 fork Code-OSS（MIT 允许商用），只改 `product.json`、默认扩展集、品牌与签名。Code-OSS / VSCodium / Cursor 都是这条路。
2. **要架构也要自定义**：使用 **Eclipse Theia**——本质是可复用的 VS Code 架构，前端可换 React。
3. **只做「像 VS Code 的编辑器」**：`Electron + monaco-editor + monaco-languageclient + xterm.js`，2–4 周可出可用 demo。

| 目标 | 推荐路径 | 理由 |
| --- | --- | --- |
| 做产品、要生态兼容 | fork Code-OSS | ROI 最高，省下数年基础建设 |
| 做产品、要深度定制 UI | Theia | 可复用架构 + 前端自由度 |
| 做差异化编辑器 | Monaco + 自研外壳 | 把省下的两年全投在差异点 |
| 学习架构 / 培养团队 | 从 `02-foundation.md` 起手 | 理解四件骨架的真实成本 |

**结论**：从 0 的正确起点不是「重写」，而是「定好骨架 + 复用 Monaco 与生态，把精力全部押在差异化的那 20%」。

---

## 6. 附录

### 6.1 最小骨架目录

```
src/
  vs/base/common/              event.ts  lifecycle.ts  uri.ts  async.ts
  vs/platform/instantiation/   instantiation.ts  instantiationService.ts
  vs/platform/files/           files.ts（IFileService + provider 注册）
  vs/platform/commands/        commands.ts
  vs/editor/                   （直接 npm i monaco-editor）
  vs/workbench/browser/        part.ts  layout.ts  workbench.ts
  vs/workbench/contrib/        explorer/  editor/  terminal/  search/
  vs/code/electron-main/       main.ts  window.ts
  app.ts                       组装：new InstantiationService(services)
```

### 6.2 立项前自查清单

- [ ] 进程边界已画清：renderer / extension host / pty host / shared process
- [ ] `lifecycle.ts` / `event.ts` / `uri.ts` / `instantiation.ts` 已跑通并有单测
- [ ] 所有资源路径统一为 `URI`，无字符串路径拼接
- [ ] 所有服务依赖只在构造函数声明，无 service locator
- [ ] 所有监听通过 `DisposableStore` 注册，泄漏追踪器已接入开发构建
- [ ] 命令 / 快捷键 / `when` 上下文键体系先于第一个功能落地
- [ ] i18n、遥测、无障碍在第一个 UI 组件出现时就已就位
- [ ] 扩展 API 版本兼容策略已书面确认
- [ ] Electron 安全基线（`contextIsolation` / `sandbox`）已开启
- [ ] RPC 全部带 `CancellationToken` 与超时

### 6.3 本仓库可参考的关键位置

| 主题 | 路径 |
| --- | --- |
| 架构与分层说明 | `.github/copilot-instructions.md` |
| Disposable 规范 | `.github/instructions/disposable.instructions.md` |
| 可观察对象 / 事件 | `.github/instructions/observables.instructions.md` |
| 设计哲学与 token | `.github/instructions/design-philosophy.instructions.md`、`design-tokens.instructions.md` |
| 测试规范 | `.github/instructions/writing-tests.instructions.md` |
| 工作台布局 | `src/vs/workbench/browser/part.ts`、`layout.ts` |
| 扩展宿主 | `src/vs/workbench/api/` |
| 内置扩展示例 | `extensions/*/package.json` 的 `contributes` 段 |

---

*以 `src/` 实际代码为准；若发现不一致，请以代码为准并回改本文。*
