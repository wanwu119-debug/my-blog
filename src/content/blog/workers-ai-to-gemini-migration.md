---
title: '把自建 AI 聊天站从 Workers AI 迁移到 Gemini：一次踩坑实录'
description: '把 Cloudflare Workers 上的自建 AI 聊天站从 Workers AI 迁移到 Gemini：方案选择、代码改造、部署步骤，以及登录、代理、数据库表和额度上的踩坑记录。'
pubDate: 2026-12-19
---

## 背景

我有一个自己用的 AI 聊天网站（ai.laviu.date），部署在 Cloudflare Workers 上。文字问答用 Workers AI 里的 GPT-OSS-20B，图片问答用 Llama 3.2 Vision。

用了一段时间，有两处不满意：20B 规模的模型在中文表达和复杂推理上偏弱；文字和图片由两个不同的模型回答，体验不统一。

这次的目标很明确：保留 Cloudflare 托管、Turnstile 人机验证和 D1 额度保护，只把模型换成更强的，并且尽量不花钱。

## 方案选择

我考虑了三条路。个人使用的话，调用量很小，所以费用不是决定性因素，关键是免费额度是否可用、中文表现、是否支持图片。

| 方案 | 费用 | 图片支持 | 说明 |
| --- | --- | --- | --- |
| 继续用 Workers AI | 有免费额度 | 需另配视觉模型 | 零改动，但模型能力有限 |
| Gemini API | 免费层（以账号实际显示为准） | 同一个模型直接支持 | 有每日请求上限，免费层内容可能用于改进 Google 产品 |
| Claude API | 按用量付费，新账号有少量测试额度 | 同一个模型直接支持 | 个人用量花费很低，没有持续免费层 |

最后的做法是三个都支持：在后端加一个 `PROVIDER` 环境变量，改一个值再部署就能切换。先用 Gemini 的免费层，Claude 留作备选。

## 代码改造思路

整个后端只有一个 `src/index.js`，原有的 Turnstile 验证、令牌签发、D1 限速和额度保护都保留，只改了模型调用这一层：

- **用环境变量切换提供方**：`PROVIDER` 取 `workers-ai`、`gemini` 或 `claude`，默认仍是原来的 Workers AI，改坏了也能一键退回。
- **统一流式格式**：Gemini 和 Claude 的流式事件格式各不相同，后端把它们都转换成前端本来就能解析的 OpenAI 风格分片，前端不用改。
- **图片请求保持非流式**：仍返回原来的 JSON 结构。Gemini 和 Claude 的模型本身就能看图，文字和图片用的是同一个模型。
- **额度保护按请求数计**：Workers AI 原本按 Neurons 估算，新提供方改成每天最多多少次请求，用 `DAILY_REQUEST_BUDGET` 配置，沿用同一张 D1 表，只是键名加了提供方前缀，不用改表结构。
- **失败退款**：上游返回错误或网络中断时，把这次预留的额度退回，避免调试时把当天额度烧光。
- **加了一句系统提示词**：让模型用用户提问的语言回答。

密钥不写进代码，Gemini 的 Key 存在 Worker 的 Secret 里：

```bash
npx wrangler secret put GEMINI_API_KEY
```

我在本地用模拟的 Gemini 和 Claude 响应写了测试，覆盖流式拼接、图片请求、额度退还、每日上限和缺少密钥等情况，确认无误后才部署。

## 部署步骤

1. 备份旧代码，再用新版 `index.js` 覆盖 `src/index.js`：

```bash
cp src/index.js src/index.js.backup-before-gemini
cp ~/Downloads/index.js src/index.js
```

2. 在 `wrangler.jsonc` 里加上 `vars`，和 `ai`、`assets` 平级：

```jsonc
"vars": {
  "PROVIDER": "gemini",
  "GEMINI_MODEL": "gemini-3.5-flash-lite",
  "DAILY_REQUEST_BUDGET": "100"
}
```

3. 先做一次不会真正部署的检查，确认变量被识别：

```bash
npx wrangler deploy --dry-run
```

4. 存入 API Key，再部署：

```bash
npx wrangler secret put GEMINI_API_KEY
npx wrangler deploy
```

5. 如果以前没有执行过限速表的迁移，还要对远程数据库执行一次：

```bash
npx wrangler d1 execute <你的数据库名> --remote --file=migrations/0002_rate_limit.sql
```

部署后访问 `/api/health`，返回的 `provider` 和 `model` 字段就是当前实际在用的模型。

## 踩坑记录

### 多行粘贴被终端打乱

把一大段 `cat > wrangler.jsonc <<'EOF'` 直接粘进终端，内容错乱，文件只写了一半。改成一条单行命令，让 Node 生成整个配置文件，没有粘贴问题：

```bash
node -e 'require("fs").writeFileSync("wrangler.jsonc", JSON.stringify({...}, null, 2)+"\n")'
```

### wrangler 登录超时

`wrangler secret put` 会触发浏览器 OAuth 登录，终端设置了代理时，授权回调超时。登录时让 localhost 不走代理即可：

```bash
NO_PROXY=localhost,127.0.0.1 npx wrangler login
```

也可以改用 Cloudflare 控制台里创建的 API Token，通过环境变量 `CLOUDFLARE_API_TOKEN` 提供，完全不需要浏览器回调。

### `fetch failed`：代理偶尔断线

存密钥、部署时偶尔出现 `fetch failed`，直接重试就能成功。可以用循环自动重试：

```bash
for i in 1 2 3; do npx wrangler deploy && break; sleep 3; done
```

`wrangler tail` 的实时日志用的是长连接，被代理掐断（`ECONNRESET`），所以没法用它看日志。

### 页面报“限速服务暂时不可用”

远程 D1 数据库里没有 `chat_rate` 表，说明限速迁移只在本地存在，没在线上执行过。用下面的命令先看表，再补执行迁移：

```bash
npx wrangler d1 execute <数据库名> --remote --command "SELECT name FROM sqlite_master WHERE type='table'"
npx wrangler d1 execute <数据库名> --remote --file=migrations/0002_rate_limit.sql
```

### Gemini 返回 402：预付费额度用完

页面只显示“模型调用失败”，因为日志看不了，改用 curl 直接测试 Key。返回的是 402，提示预付费额度耗尽。查看 AI Studio 的项目页，该项目显示为第 1 层级、需预付款：**项目一旦绑定过结算账户，就不再走免费层**。解决办法是在 AI Studio 里用**新项目**创建 Key（新项目默认是免费层），再用 `wrangler secret put` 替换。

### Gemini 返回 404：模型对新用户下线

换了免费项目的 Key 后，又报 404，提示 `gemini-2.5-flash-lite` 不再向新用户开放，建议改用 `gemini-3.5-flash-lite`。把 `wrangler.jsonc` 里的 `GEMINI_MODEL` 改掉、重新部署后恢复正常。

经验：Gemini 的模型名和免费额度变化很快，部署前最好先用 curl 直接测一次 Key 和模型，能省很多排查时间。

## 前端收尾：让页面显示真实的模型

后端切换成功后，页面右上角仍显示 GPT-OSS-20B（发图片时显示 Llama 3.2 Vision），页脚也还写着 Powered by Cloudflare Workers AI。这些文字是写死在 `public/index.html` 里的，和实际在用的模型已经不符。

先用 grep 找到相关的几行：

```bash
grep -n -i "llama\|gpt-oss\|workers ai" public/index.html
```

处理方式有三点：

- 去掉页脚里过时的 Workers AI 字样。
- 把“发图片就切换成视觉模型名”的那句逻辑改掉。
- 页面加载时请求 `/api/health`，把返回的 `model` 字段显示在标签上。以后切换模型提供方，标签会自动跟着变，不需要再改前端。

改动用一个小脚本完成：它会先把原文件备份到项目根目录，不放进 `public/`，因为那个目录里的所有文件都会被部署成公开网页。

## 总结与后续

整个迁移的核心只有一个思路：把“调用哪个模型”抽成一层，用环境变量切换。这样换模型、退回旧方案都只是改一个值再部署，风险很小。

接下来还想做两件事：给回复加上 Markdown 渲染（现在 `**` 和 `*` 会原样显示），以及检查流式回复结束后“停止”按钮能否自动恢复。

几点安全和使用上的提醒：

- API Key 只放进 Worker 的 Secret，不写进代码，也不要贴到公开的博客、截图或 Issue 里。
- 公开分享配置时，数据库 ID、账号子域名这类标识也建议先打码。
- 站点是个人使用的话，可以再加一层 Cloudflare Access，只允许自己的邮箱登录，比单靠人机验证更稳妥。
- Gemini 免费层的内容可能被用于改进产品，不要在里面输入密码、证件号等敏感信息。
- 免费额度、模型名和限制变化很快，具体数字以 Google AI Studio 里你自己账号显示的为准。
