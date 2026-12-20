# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概览

Cloud Mail —— 基于 Cloudflare Workers 的自建邮箱服务。前后端均为 JavaScript（ES Modules），无 TypeScript。包管理器统一使用 pnpm。

## 常用命令

### 后端 (mail-worker/)

```bash
cd mail-worker
pnpm install          # 安装依赖
pnpm dev              # 本地开发（wrangler dev --config wrangler-dev.toml）
pnpm deploy           # 部署到 Cloudflare Workers
pnpm test             # 部署到测试环境（wrangler deploy --config wrangler-test.toml）
```

### 前端 (mail-vue/)

```bash
cd mail-vue
pnpm install          # 安装依赖
pnpm dev              # 本地开发（连接本地后端 http://127.0.0.1:8787/api）
pnpm build            # 生产构建（输出到 ../mail-worker/dist）
pnpm remote           # 远程模式开发（连接线上 API）
```

### 格式化

后端有 Prettier 配置（`mail-worker/.prettierrc`），前端无格式化配置。两个子项目均无 ESLint 配置。

## 架构设计

### 请求流向

```
浏览器 → Cloudflare Worker (index.js fetch)
  ├── /api/* → Hono 路由 → api/ → service/ → D1/KV/R2
  ├── /static/*, /attachments/* → KV 对象存储直接返回
  └── 其他路径 → env.assets.fetch (前端 SPA 静态文件)
```

另有独立的 `email` handler 处理 Cloudflare Email Routing 的入站邮件（PostalMIME 解析），以及 `scheduled` handler 执行每日定时任务（清理验证记录、重置日发件量、完成收件）。

### 后端分层（mail-worker/src/）

- **api/** —— 路由处理层，每文件负责一组路由，直接绑定到 Hono app。仅做参数提取和响应组装，业务逻辑委托给 service
- **service/** —— 业务服务层，核心逻辑所在。每个 service 对应一个数据实体或功能域
- **entity/** —— Drizzle ORM 实体定义 + 数据库初始化。`orm.js` 创建 drizzle 实例
- **security/security.js** —— 全局中间件：JWT 校验（存储在 KV 中，TTL 由 `TOKEN_EXPIRE` 控制）、RBAC 权限检查。`exclude` 列表定义无需认证的路径，`requirePerms` 定义需要权限验证的路径，`premKey` 定义权限标识到路径的映射
- **init/init.js** —— 数据库版本化迁移系统。调用 `/api/init/<jwt_secret>` 触发，按 v1 → v1.1 → ... → v2.9 顺序执行 ALTER TABLE / CREATE TABLE 语句，每个迁移用 try-catch 包裹，幂等设计
- **hono/hono.js** —— Hono 实例创建、CORS、全局异常处理。识别 KV/D1 未绑定的错误并返回中文提示
- **model/result.js** —— 统一响应格式 `{ code, success, data, message }`
- **email/email.js** —— 使用 PostalMIME 解析入站邮件流，提取附件、写入 D1 数据库

### 前端分层（mail-vue/src/）

- **views/** —— 页面组件，按功能模块划分
- **layout/** —— 布局框架（侧栏、顶栏、主体内容区、撰写弹窗）
- **store/** —— Pinia 状态管理，启用 `pinia-plugin-persistedstate` 持久化
- **request/** —— API 请求函数，与后端 api/ 路由一一对应
- **router/** —— Vue Router，带导航守卫（检查登录状态和用户信息加载）
- **init/** —— 应用入口初始化序列：获取网站配置 → 获取用户信息 → 根据权限动态注册路由
- **perm/v-perm.js** —— 自定义指令，前端 RBAC 控制元素显隐

### 认证与权限

JWT 存储在 KV 中（key: `auth_info:<userId>`），每次请求校验 token 是否存在于 `tokens` 数组。支持多端登录。每日首次请求会刷新用户信息（日发件量等）。权限系统采用 RBAC 模型：角色(role) → 权限(perm) → 路由映射。

### 邮件发送与接收

- **发送**：集成 Resend SDK，邮件记录先写入 D1，状态由 `status` 字段追踪
- **接收**：Cloudflare Email Routing → Worker `email` handler → PostalMIME 解析 → 写入 `email` 表 + 提取附件到 `attachments` 表 → 可选转发到 Telegram Bot / 其他邮箱
- **附件**：存储在 R2，通过 `/attachments/<key>` 路径访问

### 数据库

D1（SQLite 兼容），使用 Drizzle ORM。核心表：`user`, `account`, `email`, `attachments`, `setting`, `role`, `perm`, `role_perm`, `star`, `reg_key`, `verify_record`, `oauth`。索引使用 COLLATE NOCASE 确保邮箱地址大小写不敏感。

## 多环境配置

Wrangler 配置文件按用途区分：`wrangler.toml`（生产模板）、`wrangler-dev.toml`（本地开发）、`wrangler-test.toml`（测试）、`wrangler-action.toml`（CI/CD）。前端通过 Vite mode 区分：`dev`（本地后端）、`release`（生产）、`remote`（远程后端）。

## CI/CD

GitHub Actions（`deploy-cloudflare.yml`）：push 到 main 分支时，构建前端 → 配置环境变量替换 → 创建/复用 D1 和 KV → 部署 Worker → 调用 `/api/init/<secret>` 初始化数据库迁移。

## Agent skills

### Issue tracker

Issues and specs are tracked as GitHub Issues in `Masakak/cloud-mail` via `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

Uses the five default canonical labels (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout (`GLOSSARY.md` and `docs/adr/` at the repo root). See `docs/agents/domain.md`.
