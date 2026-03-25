# Vue3 管理后台

基于 **Vite + Vue 3 + TypeScript + Vue Router** 的后台管理壳子：左侧导航菜单，右侧为页面内容区。

## 开发

```bash
npm install
npm run dev
```

浏览器访问终端里提示的本地地址（一般为 `http://localhost:5173`）。

## 构建

```bash
npm run build
npm run preview
```

## 目录说明

- `src/layouts/AdminLayout.vue` — 整体布局（侧栏 + 顶栏 + 内容区）
- `src/router/index.ts` — 路由与子页面配置
- `src/views/` — 各业务页面（已含工作台、用户管理、系统设置示例）

后续可在 `views` 中扩展页面，在 `router` 与 `AdminLayout` 的菜单中增加对应项。
