# 地基代码（可直接落地）

> 示例使用 **Tab** 缩进，符合本仓库规范（见 `.editorconfig` 与 `.github/copilot-instructions.md`）。

## 1. 生命周期 · `src/vs/base/common/lifecycle.ts`

```typescript
export interface IDisposable {
	dispose(): void;
}

export function toDisposable(fn: () => void): IDisposable {
	let disposed = false;
	return {
		dispose: () => {
			if (!disposed) {
				disposed = true;
				fn();
			}
		}
	};
}

export class DisposableStore implements IDisposable {
	private _items = new Set<IDisposable>();
	private _disposed = false;

	add<T extends IDisposable>(d: T): T {
		if (this._disposed) {
			d.dispose();
			return d;
		}
		this._items.add(d);
		return d;
	}

	clear(): void {
		const all = [...this._items];
		this._items.clear();
		for (const d of all) {
			d.dispose();
		}
	}

	dispose(): void {
		this._disposed = true;
		this.clear();
	}
}

export abstract class Disposable implements IDisposable {
	protected readonly _store = new DisposableStore();

	protected add<T extends IDisposable>(d: T): T {
		return this._store.add(d);
	}

	dispose(): void {
		this._store.dispose();
	}
}
```

**纪律要点**：创建后立即 `add()`；方法内反复创建的监听必须 `return` 给调用方注册，绝不能挂到宿主类字段上——这是 99% 内存泄漏的来源。开发期加泄漏追踪器：dispose 后若 `_items` 再被写入就警告并打印堆栈。

---

## 2. 事件 · `src/vs/base/common/event.ts`

```typescript
export interface Event<T> {
	(listener: (e: T) => void, thisArg?: unknown, disposables?: IDisposable[]): IDisposable;
}

export class Emitter<T> implements IDisposable {
	private _listeners = new Set<(e: T) => void>();
	private _queue: T[] = [];
	private _delivering = false;

	readonly event: Event<T> = (listener, thisArg, disposables) => {
		const bound = thisArg ? listener.bind(thisArg) : listener;
		this._listeners.add(bound);
		const d = toDisposable(() => this._listeners.delete(bound));
		if (disposables) {
			disposables.push(d);
		}
		return d;
	};

	fire(e: T): void {
		this._queue.push(e);
		if (this._delivering) {
			return;
		}
		this._delivering = true;
		try {
			while (this._queue.length > 0) {
				const value = this._queue.shift()!;
				for (const listener of [...this._listeners]) {
					listener(value);
				}
			}
		} finally {
			this._delivering = false;
		}
	}

	dispose(): void {
		this._listeners.clear();
		this._queue.length = 0;
	}
}
```

`_delivering` 重入队列是必须的：否则监听器内部再 `fire` 会造成顺序错乱甚至栈溢出。

---

## 3. 依赖注入 · `src/vs/platform/instantiation/common/instantiation.ts`

```typescript
export interface ServiceIdentifier<T> {
	(...args: any[]): void;
	type: T;
}

const _registry = new Map<string, ServiceIdentifier<any>>();

export function createDecorator<T>(id: string): ServiceIdentifier<T> {
	if (_registry.has(id)) {
		throw new Error(`duplicate service id: ${id}`);
	}
	const decorator = function (target: any, key: string, index: number): void {
		const brand = (target._serviceBrand ??= {});
		const deps = (brand[key] ??= []);
		deps[index] = decorator;
	} as any;
	decorator.type = undefined as unknown as T;
	_registry.set(id, decorator);
	return decorator;
}

export class InstantiationService {
	constructor(private readonly _services: ServiceCollection) {}

	createInstance<T>(ctor: new (...args: any[]) => T, ...args: any[]): T {
		const deps: any[] = (ctor as any)._serviceBrand?.[0] ?? [];
		const resolved = deps.map(d => (d ? this._services.get(d) : undefined));
		return new ctor(...resolved, ...args);
	}

	invokeFunction<R>(fn: (accessor: InstantiationService, ...args: any[]) => R, ...args: any[]): R {
		return fn(this, ...args);
	}
}
```

**两条红线**：

1. 非服务参数必须排在服务参数之前：`constructor(a: string, @IFileService fileService: IFileService)`。
2. 禁止 service locator——任何地方不得中途 `instantiationService.get(ISomething)`。服务依赖只能出现在构造函数签名里。

---

## 4. URI · `src/vs/base/common/uri.ts`

```typescript
export interface UriComponents {
	scheme: string;
	authority?: string;
	path: string;
	query?: string;
	fragment?: string;
}

export class URI {
	static from(components: UriComponents): URI;
	static file(path: string): URI;
	static parse(value: string): URI;
	static joinPath(uri: URI, ...segments: string[]): URI;

	readonly scheme: string;
	readonly authority: string;
	readonly path: string;
	readonly query: string;
	readonly fragment: string;
	readonly fsPath: string;

	with(change: Partial<UriComponents>): URI;
	toString(): string;
}
```

**永远不要用字符串拼路径。** 一切资源标识为 `URI`（含 scheme 与 authority），这是支持 `file://` / `vscode-remote://` / `memfs://` / `untitled:` 的唯一前提。这一条若第一周没定，后面就是数万行重构。

---

## 5. 布局系统

```typescript
export abstract class Part extends Disposable {
	abstract readonly element: HTMLElement;
	abstract layout(dimension: Dimension): void;

	readonly minimumWidth = 170;
	readonly maximumWidth = Number.POSITIVE_INFINITY;
}
```

- 五个 Part：`Activitybar` / `Sidebar` / `EditorArea` / `Panel` / `Statusbar`。
- 两层 `SplitView`（水平外壳 + 垂直外壳），`Grid` 负责 Part 内部布局。
- ViewState 存入 `IStorageService`，下次启动原样恢复。
- 拖拽与尺寸变化用 `ResizeObserver` 节流到 `requestAnimationFrame`。

**不要用 CSS Grid / Flex 实现整体布局**：需要精确像素、拖拽、min/max 约束时，自研 SplitView 反而更简单可控（本仓库 `src/vs/base/browser/ui/splitview/` 约 2000 行）。

---

## 6. 贡献点体系

```typescript
export interface IRegistry {
	as<T>(id: string): { get(ctor: new () => T): T };
}

const _impls = new Map<string, unknown>();

export const Registry: IRegistry = {
	as: id => ({
		get: (ctor: new () => unknown) => {
			if (!_impls.has(id)) {
				_impls.set(id, new ctor());
			}
			return _impls.get(id) as any;
		}
	})
};
```

配套两件必备工具：

| 工具 | 作用 |
| --- | --- |
| `CommandsRegistry` | 所有能力都是 command id，UI 只 `executeCommand(id)` |
| `KeybindingsRegistry` + `IContextKeyService` | 用 `when` 表达式控制可见性与可执行性 |

**判断标准**：主流程中出现 `if (x === 'git')` 就说明这里该是贡献点。本仓库 `extensions/git/package.json` 正是靠 `contributes` 零侵入挂进 workbench。
