# CLAUDE.md

Cloud Mail —— 基于 Cloudflare Workers 的自建邮箱服务。前后端均为 JavaScript（ES Modules），包管理器统一使用 `pnpm`。

## 构建与验收命令

```bash
# 前端 (mail-vue/)：生产构建输出到 ../mail-worker/dist
pnpm --dir mail-vue install --frozen-lockfile
pnpm --dir mail-vue run build        # 生产构建（dev 连 127.0.0.1:8787，remote 连线上）

# 后端 (mail-worker/)
pnpm --dir mail-worker install --frozen-lockfile
pnpm --dir mail-worker run dev       # 本地开发（wrangler-dev.toml）
pnpm --dir mail-worker exec wrangler deploy --dry-run   # 部署前打包与绑定校验
```

后端格式化配置在 `mail-worker/.prettierrc`，前后端均无 ESLint。改动 Worker 配置或代码后，以 `mail-vue` 构建通过且 `wrangler deploy --dry-run` 绑定清单完整为验收基线。

## 架构概览

### Worker 请求入口（`mail-worker/src/index.js`）

```
请求 → Cloudflare Worker
  ├── /realtime                       → WebSocket 升级 → MailHub Durable Object
  ├── /proxy                          → proxyService 代理站外邮件图片（防追踪）
  ├── /api/*                          → Hono 路由（hono/webs.js → api/ → service/ → dao/ & entity/）
  ├── /oss/*, /static/*, /attachments/* → r2Service.toObjResp 统一存储代理（优先级 S3 > R2 > KV）
  └── 其他静态路径                     → Cloudflare Assets 直接服务（run_worker_first 仅放行上述动态路径）
```

- **入站邮件（`email/email.js`）**：Cloudflare Email Routing → PostalMIME 解析 → 黑名单过滤 → 写 D1 `email`/`attachments` → 按配置执行 Workers AI 验证码提取、Telegram 推送、Webhook、邮件转发与 WebSocket 实时通知。
- **定时任务（`scheduled`，Cron `0 * * * *`）**：清理验证记录、UTC 0 点重置日发件量、补全收件、按保留天数自动清理旧邮件、刷新分析缓存、清理未绑定 OAuth 用户。

### 关键约定与暗知识

- **认证与 RBAC**：JWT 存 KV（`auth-uid:<userId>`，TTL 30 天，`const/constant.js` 的 `AUTH_GEN` 控制全局令牌代际）；`security/security.js` 维护 `exclude`、`requirePerms` 与 `premKey` 路由权限映射。
- **开关常量惯例**：`const/entity-const.js` 中 `settingConst` 的多数开关以 `0` 表示开启、`1` 表示关闭（如 `aiCode`、`loginVerify`、`register`、`forwardStatus`），修改系统设置逻辑前以该文件为准。
- **对象存储与防 XSS**：`r2Service` 读取小写绑定 `env.r2`，响应头经 `utils/att-headers.js` 统一加固；前端使用 DOMPurify 清洗邮件 HTML。
- **邮件发送与转发**：支持 Cloudflare Email Sending（`env.email`）与 Resend SDK；站内转发使用 `env.forward`。排查发件、DNS 认证、Resend 限额或 Webhook 回调前读 `docs/resend.md`。
- **数据库迁移**：D1（SQLite）+ Drizzle ORM，幂等迁移集中在 `init/init.js`（`intDB`、`v2_3DB`–`v3_6DB`）。变更表结构或 `setting` 列后调用 `GET /api/init/<jwt_secret>` 完成迁移并刷新 KV `setting:` 缓存。
- **前端结构（`mail-vue/src/`）**：`init/` 负责启动序列（站点配置 → 用户信息 → 动态路由），`websocket/` 维护实时推送连接，`store/` 使用 Pinia + 持久化，`perm/v-perm.js` 控制按钮级权限显隐。

## Cloudflare 部署与绑定约束

- **生产部署链路**：Cloudflare Workers Builds 监听 `Masakak/cloud-mail` 的 `main` 分支（根目录 `/mail-worker`，命令 `npx wrangler deploy`）。
- **配置边界**：[mail-worker/wrangler.toml](mail-worker/wrangler.toml) 声明全部资源绑定（`db`、`kv`、`r2`、`ws`、`ai`、`forward`、`assets`）以及 `keep_vars = true`、`workers_dev = false`、`preview_urls = false`；保持 D1/KV/R2 绑定显式声明，避免自动部署覆盖线上绑定。
- **机密与路由**：`admin`、`domain`、`jwt_secret` 与自定义域名 `mail.binxian.dpdns.org`（前置 Cloudflare Access）在 Cloudflare Dashboard 维护，密钥不进仓库。
- **分支触发**：账号配置了非 `main` 分支的 `wrangler versions upload` 触发器，纯本地备份分支保留在本地即可。

## Agent skills

- **Issue tracker**：处理需求、缺陷或规划任务前读 `docs/agents/issue-tracker.md`（使用 `gh` 管理 `Masakak/cloud-mail` Issues）。
- **Triage labels**：分诊或标记 Issue 前读 `docs/agents/triage-labels.md`。
- **Domain docs**：探索领域概念或记录架构决策前读 `docs/agents/domain.md`（单上下文布局：仓库根 `GLOSSARY.md` 与 `docs/adr/`）。
