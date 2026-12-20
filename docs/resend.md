# Resend 发件服务说明

本项目通过 [Resend](https://resend.com/) 处理 `binxian.dpdns.org` 的站外发件（东京区域 `ap-northeast-1`）。

## 发件链路与代码位置

- **配置存储**：API Key 存于 D1 `setting.resend_tokens`（JSON 对象，按域名映射，如 `{"binxian.dpdns.org":"re_..."}`），并缓存于 KV `setting:`；全局开关为 `setting.send`（`0` 开启、`1` 关闭）。密钥仅在 Cloud Mail 后台系统设置维护，不写入代码仓库。
- **路由优先级（`mail-worker/src/service/email-service.js`）**：
  1. 全部收件人均为站内域名邮箱 → 本地直投，不调用第三方服务。
  2. 存在站外收件人 → 优先使用 `env.email`（Cloudflare Email Sending，当前未绑定），未绑定时回退到 `resendTokens[domain]`。
- **单发与批量限制**：
  - 普通发件调用 `resend.emails.send`。
  - 分开发送（`separate`）调用 `resend.batch.send`（严格校验模式），单次上限 100 位收件人，且不支持附件（含正文内嵌图片）。

## DNS 认证记录（`binxian.dpdns.org`）

| 用途 | 记录类型 | 主机名 | 记录值 |
| --- | --- | --- | --- |
| Resend Forge Return-Path（DNS-only） | `CNAME` | `frg.binxian.dpdns.org` | `send.forge.rmta.net` |
| Resend 传统退信路由（Return-Path） | `MX` | `send.binxian.dpdns.org` | `10 feedback-smtp.ap-northeast-1.amazonses.com` |
| Resend 传统发件 SPF | `TXT` | `send.binxian.dpdns.org` | `v=spf1 include:amazonses.com ~all` |
| Resend DKIM 签名 | `TXT` | `resend._domainkey.binxian.dpdns.org` | Resend 分配的 RSA 公钥 |
| 域名 DMARC 策略 | `TXT` | `_dmarc.binxian.dpdns.org` | `v=DMARC1; p=quarantine; adkim=r; aspf=r; pct=100;` |
| 根域 SPF（Cloudflare Email Routing） | `TXT` | `binxian.dpdns.org` | `v=spf1 include:_spf.mx.cloudflare.net ~all` |

`binxian.dpdns.org` 已启用 Resend Forge（`frg.binxian.dpdns.org` 为纯 DNS 解析、关闭 Cloudflare 代理，与传统 `send.binxian.dpdns.org` 共存以平滑切换）；DKIM 通过 `resend._domainkey.binxian.dpdns.org` 对根域签名以通过 DMARC `adkim=r` 对齐。

## Webhook 与 Cloudflare Access 边界

- **回调入口**：`POST /api/webhooks`（`mail-worker/src/api/resend-api.js` → `mail-worker/src/service/resend-service.js`），用于将 `email.delivered`、`email.bounced`、`email.complained`、`email.delivery_delayed`、`email.failed` 事件回写到 D1 `email.status`。
- **安全约束**：当前 `/api/webhooks` 未校验 Resend Svix 签名，且 `mail.binxian.dpdns.org` 全站前置 Cloudflare Access。因此 Resend 回调会被 Access 拦截（不影响实际发件送达，仅发件记录停留在 `SENT` 状态）。
  - 保持全站 Access 封闭时：在 Resend 控制台停用该 Webhook，避免无意义重试告警。
  - 若需送达/退信状态回写：需同时给 `/api/webhooks` 补齐 Svix 签名校验并配置独立的 Access Bypass 规则。

## 密钥与运维约定

- **最小权限**：Cloud Mail 仅调用发件接口，Resend API Key 应使用仅限 `binxian.dpdns.org` 域名的 **Sending access** 权限，避免使用账户级 Full access 密钥。
- **免费额度参考**：Resend 免费层为 3,000 封/月、100 封/天；日发件计数同时记入 KV `send_day_count:<YYYY-MM-DD>`。
