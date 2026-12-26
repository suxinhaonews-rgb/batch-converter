# 专注刊 · Discord 双向同步部署说明（绑定现有 NOTES 线程版）

让「课堂笔记」页面与 Discord 服务器**双向同步**：

- **页面 → Discord**：保存的笔记推送到对应主题频道的 `NOTES` 线程，以卡片（embed）发送。
- **Discord → 页面**：`NOTES` 线程里的文字/图片消息拉回网页当前频道，显示为 `作者 · Discord` 卡片。

链路：

```
浏览器页面 ──Supabase REST──> Supabase 数据库 <──每分钟 cron── Cloudflare Worker ──HTTP API──> Discord 服务器（NOTES 线程）
```

机器人 Token、Supabase service key 只存在 Worker 服务端，**不写进网页文件**。

> 当前模式：`BIND_ONLY = "1"`。Worker **不新建、不改名、不删除** Discord 频道，只把网页四个主题频道绑定到已有的 NOTES 线程。

---

## 文件清单

| 文件 | 作用 |
|---|---|
| `schema.sql` | 三张表 `dc_channels / dc_outbox / dc_messages`、RLS 策略、表级 GRANT（含 `authenticated` 与 `service_role`），执行一次 |
| `worker.js` | Cloudflare Worker：绑定对账、推送笔记到线程、拉取线程发言；含 `/health /channels /debug /pull /retry` 辅助端点 |
| `wrangler.toml` | Worker 配置：`BIND_ONLY="1"`、`SYNC_DELETE="0"`、Guild ID、Supabase URL；Secrets 不写在这里 |
| `../index.html` | 「Discord 同步」按钮、设置弹窗、绑定表 `DC_BINDINGS`、收发逻辑 |

---

## 一、Supabase 建表与授权

1. 项目 → **SQL Editor → New query**，粘贴 `schema.sql` 全文 → **Run**。
2. **Table Editor** 应出现三张表：`dc_channels`、`dc_outbox`、`dc_messages`。
3. `schema.sql` 末尾的 GRANT 必须成功执行：
   - 缺 `authenticated` 授权 → 网页读频道映射报 `HTTP 403 permission denied for table dc_channels`。
   - 缺 `service_role` 授权 → Worker 读写队列报 `Supabase 403 permission denied`。
4. **Settings → API**：
   - 网页用 publishable key（`sb_publishable_...`，已写在 `index.html`）。
   - Worker 用 **service_role secret（`sb_secret_...`）**，不要用 publishable key 代替。
5. 账号模型：网页登录邮箱为 `<ID 小写>@sufocus.local`，例如 `suxinhaonews@sufocus.local`。

## 二、Discord 机器人

1. <https://discord.com/developers/applications> → 应用「专注刊同步」（Client ID `1586401039727468557`）。
2. **Bot** 页 → **Reset Token** 复制 Token（只显示一次，存好）。
3. 同一页打开 **MESSAGE CONTENT INTENT** → **Save Changes**（不然后拉回的消息正文为空）。
4. 邀请链接（权限整数 `274995728`：查看频道、发送消息、嵌入链接、附件、读取历史、**在线程中发送消息**）：

   ```
   https://discord.com/api/oauth2/authorize?client_id=1586401039727468557&permissions=274995728&scope=bot
   ```

   选服务器授权；成员列表应出现「专注刊同步」。
5. 服务器 ID（Guild）：`1586375753778335817`。

## 三、绑定关系（网页频道 ↔ NOTES 线程）

绑定表在 `index.html` 的 `DC_BINDINGS`（Discord 同步代码段开头）；同名显示映射在 `DC_DISPLAY_NAMES`：这四个频道在网页界面直接显示 Discord 英文名，内部 `id` 不变。

| 网页频道 | NOTES 线程 ID |
|---|---|
| 应用视觉 `2026a-applied-visual-arts` | `1586376543981146235` |
| 动态设计 `2026a-design-in-motion` | `1586377029920628787` |
| 数字插画 `2026a-digital-illustration` | `1586377724711272458` |
| 数字摄影 `2026a-digital-photography` | `1586378473574768700` |

旧版「公告 / 考核 / 人体结构」频道已从默认清单移除；如需恢复，把 id 加回 `index.html` 的 `COMMUNITIES` 即可（未绑定 Discord，仅本地 + Supabase 保存）。

修改绑定：改 `DC_BINDINGS` 中对应 `dc` 线程 ID 即可；线程 ID 可用 `GET /channels?key=<WEBHOOK_KEY>` 查看（线程另需 `GET /debug?key=...` 的 `latest`/`threads` 段确认）。

## 四、部署 Worker（免费额度够用）

```bash
cd discord
npm install -g wrangler      # 首次
wrangler login

# Secrets（命令行逐行执行，不要贴进代码或网页）
wrangler secret put DISCORD_BOT_TOKEN
wrangler secret put SUPABASE_SERVICE_KEY
wrangler secret put WEBHOOK_KEY

wrangler deploy
```

`wrangler.toml` 已含：`DISCORD_GUILD_ID`、`SUPABASE_URL`、`BIND_ONLY="1"`、`SYNC_DELETE="0"`；`DISCORD_CATEGORY_ID` 在绑定模式下留空。

已部署地址：`https://suxianhao-discord-sync.focusstudy.workers.dev`，Cron `* * * * *`（每分钟）。

辅助端点（均需 `?key=<WEBHOOK_KEY>`，`/health` 除外）：

| 路径 | 作用 |
|---|---|
| `/health` | 健康检查，返回 `ok` |
| `/channels` | 列出服务器频道 |
| `/debug` | 绑定行状态、待发队列、已拉消息、线程原始最新消息 |
| `/pull` | 立即执行一轮 对账 + 推送 + 拉取（网页「立即拉取」调用） |
| `/retry` | 把 `failed` 待发行重置为 `pending` 并重跑一轮 |

## 五、网页启用同步

1. 打开 `index.html`，先登录账号（未登录不收发数据）。
2. 课堂笔记 → **Discord 同步**：
   - Worker 地址：`https://suxianhao-discord-sync.focusstudy.workers.dev`
   - 触发密钥：与 `WEBHOOK_KEY` 一致（当前值 `centersu0112`，仅本地使用）
   - 勾选 **启用双向同步** → **保存设置**
3. 列表中四个主题频道显示「已绑定 · …NOTES」；未绑定频道显示「未绑定 · 仅本机/云端保存」。
4. 在绑定频道写笔记保存 → 点 **立即拉取**（或等 cron）→ NOTES 线程出现机器人卡片。
5. 在 NOTES 线程发文字/图片 → 点 **立即拉取** → 网页当前频道底部出现 `作者 · Discord` 卡片。

## 行为规则

- 只同步 **NOTES 线程**；`FINAL / REF / HOMEWORK` 线程不参与。
- 网页笔记只推送标题 + 正文文字；图片不发往 Discord。Discord 图片附件（`image/*`）会在网页卡片中显示缩略图。
- 绑定模式不自动建频道；新增网页频道如需同步，先在 Discord 建 NOTES 线程，再补 `DC_BINDINGS` 一行。
- `SYNC_DELETE="0"`：页面删频道不会删 Discord 内容。
- `dc_outbox.failed` 的错误在 `/debug` 的 `outbox` 段查看；修复后调用 `/retry` 重发。

## 常见问题

| 现象 | 排查 |
|---|---|
| 网页「频道映射读取失败：HTTP 403」 | 重跑 `schema.sql` 的 GRANT 段（`authenticated` 授权） |
| Worker 报 `Supabase 403 permission denied` | GRANT 里缺 `service_role` 授权；且确认 `SUPABASE_SERVICE_KEY` 是 `sb_secret_` 而非 publishable key |
| 笔记发出报 `Discord 404 Unknown Channel` | 线程 ID 写错；或 BigInt 精度问题（代码已用 `dc_id::text` 修复，勿改回 `select=*` 直读） |
| Discord 卡片发出但线程里看不到 | 确认消息发在 NOTES **线程内部**，不是父频道主输入框 |
| 拉回卡片正文空白 | Developer Portal → Bot → MESSAGE CONTENT INTENT 已开并保存；旧空白行可用 `delete from public.dc_messages; update public.dc_channels set last_msg_id=0;` 后 `/pull` 重拉 |
| 机器人无法在线程发言 | 邀请权限码必须含 `274995728`（含 Send Messages in Threads），旧 `116752` 不够 |
| 想临时关闭 | 弹窗取消勾选「启用双向同步」，数据保留不删 |
