# 木兰低空平台 V4 前端（Simple Admin Vben5 UI v1.9.0 / Vue 3）

配套 [mulan-backend-simple-admin](https://github.com/Jokerboozp/mulan-backend-simple-admin)（Simple Admin v1.9.0 分布式微服务后端）的前端工程，基于 **Vue 3 + Vben Admin 5 + Ant Design Vue + Vite + TypeScript**，内置登录认证、动态菜单权限、部门/角色/字典/API 权限管理等完整底座页面。

---

## 技术栈

- **框架与构建**：Vue 3 · Vben Admin 5 · Vite · TypeScript · pnpm · Turborepo
- **UI 与状态**：Ant Design Vue · Pinia · VxeTable · Tailwind CSS · ECharts

---

## 快速开始

### 1. 安装依赖

```powershell
pnpm install
```

### 2. 开发代理配置

默认代理配置位于 `apps/simple-admin-core/vite.config.mts`：

- 开发端口：`5666`
- `/sys-api` → `http://localhost:9100/`（`core-api` 底座服务）
- `/mulan` → `http://localhost:9200/`（`mulan-api` 木兰低空业务微服务）

### 3. 启动开发与构建

```powershell
# 启动开发服务
pnpm dev

# 生产构建
pnpm build
```

---

## 致谢

本项目基于开源项目 [Simple Admin Vben5 UI v1.9.0](https://github.com/suyuan32/simple-admin-vben5-ui/releases/tag/v1.9.0) 二次开发，遵循原项目开源协议（见 [LICENSE](LICENSE)）。
