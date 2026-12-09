# Changelog

All notable changes to this project are documented in this file.

## 0.2.4

### Fixed

- **窄窗口 / 侧栏收起时设置弹层被裁剪**：弹层原来直接渲染在 `sidebar.settings` 槽位内，`position: fixed` 会以带 `transform` 的侧栏列为包含块，再被 `overflow: hidden` 裁到侧栏宽度（实测 703px 下只剩 52px，聊天区盖在上面）。改为使用 `react-dom` 的 `createPortal` 挂到 `document.body`，不再受侧栏变换或裁剪影响。
- **缺少焦点陷阱与 Escape 关闭**：弹层现在调用官方 `useModalLayer(panelRef, true, onClose)`，由 DSH 统一处理焦点进入/循环、Escape 关闭和焦点恢复；对话框本身加 `tabIndex: -1`。

## 0.2.3

### Changed

- 版本号与 AICO 内部分发版 `@aico/dsh-settings-hub` 统一为 `0.2.3`。本版无功能变更，代码内容与 `0.1.4` 相同。

## 0.1.4

### Fixed

- **分组拖动与子项拖动的指示器混用**：拖动插件分组标题时，不再把插入线画在子项上，也不会显示子项的 2px 细线。分组只在分组标题之间定位，使用 3px 主色粗线 + 整行浅色底；子项保留原来的 2px 次级色细线，仅左侧缩进到内容列（`left: 32px`）。
- **插入位置与指示线不一致**：改为由同一个「指针是否落在目标行下半部分」的判定同时决定指示线画在上边还是下边、以及松手后插入到目标之前还是之后。向下拖 A 越过 B、再回到 B 上半区时，松手后 A 一定落在 B 上方，不会再出现「线在 B 上方、结果落到 B 下方」。

## 0.1.3

### Fixed

- **桌面端（DeepSeek Harness 桌面应用）无法使用本插件** —— 插件加载成功但渲染崩溃，设置面板被 ErrorBoundary 接住，表现为「扩展设置项」不出现。三处根因：
  - `index.js` 把 profile 目录硬编码为 `~/.dsh/profiles/web`，而桌面端使用独立的 `~/.dsh/profiles/desktop`，导致读到错误的插件依赖表、分组归属全部算错。改为从插件自身位置向上查找 `dsh-profile-*` 命名的 profile 根目录，两种 profile 自动各认各的。
  - `ctx.slots.hostFace()` 由 `@deepseek-ai/dsh-client-runtime` 提供，而桌面端使用的 DSH 0.2.x 已不再携带该包（功能迁移至 `@deepseek-ai/dsh-client-ui-renderer`），调用返回 `undefined` 后读取属性抛错。改为拿不到时降级为空 kit，不影响不依赖宿主数据面的设置项渲染。
  - DSH 0.2.x 将图标导出名从「像素尺寸」改为「视觉权重」（`IconSettingsOutline16` → `IconSettingsOutlineMedium` / `Regular` / `Artwork`），旧名不存在，传入 `undefined` 触发 React error #130。新增带 fallback 的图标查找，同时兼容 0.1.x 与 0.2.x 两套命名。

- **「扩展设置项」展开后只有分组标题、没有任何子项**（DSH 0.2.x）。分组原本靠正则从模块 `apply()` 源码里抓 `id:` 字面量来推测，而 0.2.x 把设置项注册移出了 `apply()`，抓到的多是别的插槽的 id（例如 `task-board`）；这些 id 在真实槽位里不存在，逐项查找时被 `.filter(Boolean)` 全部丢弃。
  - 改为以槽位里**实际存在的**条目为准，模块扫描只用于「归属到哪个插件」，绝不凭空生成 id。
  - 归属按强弱依次尝试：条目自带的 `registrant`（仅当它是像样的包名）→ 模块 `apply()` 内联了 `id: "<section>"` → 模块 `apply()` 中出现该 id 字面量 → 按 token 前缀匹配模块 id（`archived-sessions` ↔ `dsh-session-archive`）。
  - 仍未归属的条目放入「其他插件」兜底组，**不再静默消失**——用户装了的设置项必须能被找到。
  - 槽位内容变化时（插件晚于首次渲染加载）会重新扫描。

### Changed

- `package.json` 的 `inject` 移除 `@deepseek-ai/dsh-client-runtime`（0.2.x 中已不存在）。

## 0.1.2

### Fixed

- 设置面板初始化崩溃：provider profile 缺少 `"modules"` 注入声明，导致无法访问 `ctx.modules`，整个 `llm-pi-ai` 段挂载失败且日志无任何输出。
- 「扩展设置项」展开为空：改为从框架提供的 `ctx.modules.loadCache` 读取插件清单，不再依赖不存在的 `window.__DSH_MODULES__`。

## 0.1.1

### Added

- 首个公开版本：统一管理第三方插件设置项，支持自动发现、按父插件分组、拖拽排序。
