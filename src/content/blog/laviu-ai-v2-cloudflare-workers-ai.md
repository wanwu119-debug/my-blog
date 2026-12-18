---
title: '从零搭建 LAVIU AI V2：Cloudflare Workers AI 部署与故障排查实录'
description: '记录用 Cloudflare Workers AI、Turnstile 和 Wrangler 部署第二版 AI 对话应用的过程，以及 SSE 流式输出故障的排查。'
pubDate: '2026-12-17'
---

# 从零搭建 LAVIU AI V2：Cloudflare Workers AI 部署与故障排查实录

> 整理日期：2026-12-17；实际操作：2026-12-17  
> 本文按当天操作记录整理。账号、Account ID、密钥等敏感信息不公开。对没有完整记录的细节会明确标注，不编造。

## 一、项目目标与架构

本次从独立项目开始搭建第二版 LAVIU AI，没有覆盖旧版 Worker。

- Worker：`laviu-ai-v2`
- 模型：`@cf/openai/gpt-oss-20b`
- 前端：静态 HTML，文件位于 `public/index.html`
- Worker 入口：`src/index.js`
- AI 绑定：`env.AI`
- 静态资源绑定：`env.ASSETS`
- API：`/api/health`、`/api/auth`、`/api/chat`
- 安全：Cloudflare Turnstile、短期 Bearer Token、Origin 校验、限流
- 项目目录：`C:\Users\<Windows用户>\Desktop\laviu-ai-v2`
- 最终地址：`https://laviu-ai-v2.wanwu119.workers.dev`

典型项目结构（具体以本地文件为准）：

```text
laviu-ai-v2/
├── public/
│   └── index.html
├── src/
│   └── index.js
├── package.json
└── wrangler.toml 或 wrangler.jsonc
```

`public/index.html` 负责页面、Turnstile 组件和对话显示；`src/index.js` 负责 API 路由、验证、令牌、限流和模型调用；Wrangler 配置负责 Worker、Assets 和 AI binding。

## 二、Windows 环境准备

### 1. 检查 Node.js

在 PowerShell 执行：

```powershell
node -v
npm -v
npx -v
```

当天环境记录为 Node.js `v26.15.0`、npm/npx `11.21.3`，Wrangler `4.175.0`。

### 2. PowerShell 阻止 npm.ps1 / npx.ps1

直接执行 `npm` 或 `npx` 时，PowerShell 可能因脚本执行策略阻止对应的 `.ps1` 文件。当天没有修改系统执行策略，而是改用 Windows 命令包装器：

```powershell
npm.cmd -v
npx.cmd -v
```

后续统一使用 `npm.cmd`、`npx.cmd`，例如：

```powershell
cd "$HOME\Desktop\laviu-ai-v2"
npm.cmd install
npx.cmd wrangler --version
```

依赖安装完成，记录显示安装 79 个 package、0 vulnerabilities；Wrangler 所需的 `esbuild` 和 `workerd` 组件也完成安装。

## 三、登录 Cloudflare

先尝试：

```powershell
npx.cmd wrangler login
```

### 遇到的问题：localhost 回调失败

浏览器授权流程出现：

```text
ERR_CONNECTION_REFUSED
```

即本地 OAuth 回调地址无法连接。这不是 Worker 代码错误，也不代表 Cloudflare 账号没有权限。

### 解决：设备授权

改用：

```powershell
npx.cmd wrangler login --device
```

按照终端提示打开授权页面并完成登录。检查登录状态：

```powershell
npx.cmd wrangler whoami
```

当天使用设备授权成功，Wrangler 版本为 `4.175.0`。博客中不应公开账号邮箱和 Account ID。

## 四、Cloudflare 资源和配置

### 1. Workers AI 绑定

在 Cloudflare 控制台确认 Workers AI 可用，并给 Worker 配置 AI binding，变量名为：

```text
AI
```

后端通过 binding 调用模型：

```javascript
const result = await env.AI.run("@cf/openai/gpt-oss-20b", {
  messages,
  stream: true
});
```

`AI` 是绑定变量名，`@cf/openai/gpt-oss-20b` 是模型标识。

### 2. 静态 Assets 绑定

配置静态资源目录 `public`，Worker 通过 `env.ASSETS` 提供网页资源。当天部署结果确认存在 `env.AI`、`env.ASSETS` 两个绑定，并上传了 `/index.html`。

### 3. Turnstile 站点

在 Cloudflare Turnstile 创建站点，模式选择托管（Managed），Hostname 应与用户实际打开页面的域名一致。

前后端使用不同的 Key：
- Sitekey：公开值，放在前端页面。
- Secret Key：私密值，只存放在 Worker Secret 中。

不要把 Secret Key、Token 或账号资料写入博客。

## 五、配置 Worker Secrets

本项目使用：

| Secret 名称 | 用途 |
|---|---|
| `TOKEN_SECRET` | 签发和验证短期访问令牌 |
| `TURNSTILE_SECRET` | 服务端验证 Turnstile 响应 |

生成随机的 32 字节密钥示例：

```powershell
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

按提示设置 Token Secret：

```powershell
npx.cmd wrangler secret put TOKEN_SECRET
```

再设置 Turnstile Secret：

```powershell
npx.cmd wrangler secret put TURNSTILE_SECRET
```

在 Wrangler 提示输入时粘贴对应密钥。不要把密钥写入源码、前端或 Git 仓库。

### 小插曲：把成功输出误当命令

设置 `TURNSTILE_SECRET` 后，Wrangler 输出：

```text
Success! Uploaded secret TURNSTILE_SECRET
```

这行是程序输出，不是下一条 PowerShell 命令。当天误将它粘贴到命令行，因此出现 `CommandNotFoundException`。这不代表 Secret 上传失败；上传动作本身已经成功。

## 六、部署 Worker

在项目根目录执行：

```powershell
cd "$HOME\Desktop\laviu-ai-v2"
npx.cmd wrangler deploy
```

当天部署成功，Worker 名称为 `laviu-ai-v2`，地址：

```text
https://laviu-ai-v2.wanwu119.workers.dev
```

部署结果确认：
- Worker 发布成功；
- `env.AI` 绑定存在；
- `env.ASSETS` 绑定存在；
- `/index.html` 已上传。

## 七、Turnstile 显示但提示验证不可用

初次打开页面时，页面和 Turnstile 组件能够显示，但提示：

```text
验证暂时不可用，请刷新页面后重试
```

按顺序做了以下检查。

### 1. DNS

```powershell
nslookup challenges.cloudflare.com
```

解析正常。

### 2. HTTPS 端口连通性

```powershell
Test-NetConnection challenges.cloudflare.com -Port 443
```

当天结果：

```text
TcpTestSucceeded : True
```

说明 TCP 443 可以连通。

### 3. Turnstile 前端脚本

浏览器 Network 中脚本请求返回 HTTP `200`，Content-Type 为 `application/javascript; charset=UTF-8`，说明脚本资源能够加载。

### 4. 控制台 Hostname 检查

控制台确认模式为 Managed，但当时 Hostnames 数量显示为 `0`。因此需要重点检查 Turnstile 站点允许的 Hostname 是否包含实际访问页面的主机名，尤其当页面通过 `workers.dev` 地址访问时。

**记录边界：** 当天确实发现 Hostnames 数量为 0，但现有记录不足以证明它是唯一根因，也没有足够证据记录最终验证恢复的确切配置步骤。发布前应在 Turnstile 控制台确认 Hostname，并实际完成一次验证测试。

## 八、PowerShell API 测试出现 JSON 错误

测试 `/api/chat` 时曾出现：

```text
Unexpected end of JSON input
```

当时 PowerShell 请求执行顺序有误：请求发送时 `$body` 尚未正确赋值，导致请求体为空或不完整。

正确做法是先创建 JSON，再发送请求：

```powershell
$body = @{
    messages = @(
        @{
            role = "user"
            content = "你好，请介绍一下你自己。"
        }
    )
} | ConvertTo-Json -Depth 10
```

正式接口有 Bearer Token 鉴权，因此完整请求还必须先通过 Turnstile 并调用 `/api/auth` 取得有效令牌，然后在请求头加入：

```text
Authorization: Bearer <有效令牌>
```

示例请求（`$token` 必须是刚取得的有效令牌）：

```powershell
Invoke-RestMethod `
  -Uri "https://laviu-ai-v2.wanwu119.workers.dev/api/chat" `
  -Method POST `
  -ContentType "application/json" `
  -Headers @{ Authorization = "Bearer $token" } `
  -Body $body
```

不要把真实 Token 放进博客或公开截图。

## 九、接口返回“接口不存在”

曾看到：

```json
{"error":"接口不存在"}
```

这类响应首先要检查请求是否发到正确 Worker、路径是否正确、HTTP 方法是否符合路由要求，以及最新代码是否已经部署。重点核对：

- `/api/health`
- `/api/auth`
- `/api/chat`

首页能打开，不代表任意 API 路径都存在；也不要把首页 URL 当成 API URL。

## 十、核心故障：HTTP 200，但网页说模型没有返回文本

这是当天最关键的故障。

表现：
- `/api/health` 正常；
- `/api/chat` 在浏览器 Network 中返回 HTTP 200；
- 网页却提示“请求失败：模型没有返回文本，请稍后重试”；
- 模型调用请求已发出，但网页没有正确显示文本。

### 1. 原来的流式处理

后端曾把 Workers AI 返回的流交给自定义函数：

```javascript
streamToSSE(result)
```

前端按 OpenAI 风格 SSE 数据读取：

```javascript
payload.choices?.[0]?.delta?.content
```

后端重新包装数据与前端预期的事件结构不匹配，导致前端未能提取出文本。需要注意：当天没有保存完整的原始 SSE 数据，因此不能把某个具体字段缺失说成已证实的唯一根因；确认的问题是流的二次处理与前端解析方式之间存在不匹配。

### 2. 后端修复：直接返回 Workers AI 原始流

原先类似：

```javascript
return new Response(streamToSSE(result), {
  headers: {
    ...cors,
    "content-type": "text/event-stream; charset=utf-8",
    "cache-control": "no-cache, no-transform",
    "x-content-type-options": "nosniff"
  }
});
```

调整为：

```javascript
return new Response(result, {
  headers: {
    ...cors,
    "content-type": "text/event-stream; charset=utf-8",
    "cache-control": "no-cache, no-transform",
    "x-content-type-options": "nosniff"
  }
});
```

关键点：不再用自定义 `streamToSSE()` 二次解析和包装流，而是把 Workers AI 返回的 ReadableStream 直接交给浏览器。

### 3. 前端修复：兼容文本字段

前端原先主要读取：

```javascript
const delta = payload.choices?.[0]?.delta?.content;
```

调整为：

```javascript
const chunkText =
  payload.choices?.[0]?.delta?.content ??
  payload.response ??
  "";

if (typeof chunkText === "string" && chunkText) {
  answer += chunkText;
  updateBubble();
}
```

这样同时兼容 OpenAI 风格的 `choices[0].delta.content` 和包含 `response` 的数据块。

### 4. 重新部署并测试

代码修改后重新部署：

```powershell
npx.cmd wrangler deploy
```

网页端测试结果：
- 输入“你好。”，AI 正常返回中文问候；
- 输入“你能帮我做什么？”，AI 正常返回中文能力介绍。

这证明第二版的中文对话链路已经恢复。**但当天记录只能确认回答正常显示，不能单凭此断言逐字流式效果已完全验收。** 还应观察回答是否随着数据块持续出现，而不是完整生成后一次显示。

## 十一、最终检查结果

| 项目 | 当天记录 |
|---|---|
| Worker `laviu-ai-v2` | 部署成功 |
| Workers AI `env.AI` | 已确认绑定 |
| Assets `env.ASSETS` | 已确认绑定 |
| `/index.html` | 已上传 |
| `/api/health` | 正常 |
| `/api/chat` | 修复后正常对话 |
| GPT-OSS-20B 中文回答 | 测试正常 |
| `TOKEN_SECRET` | 已配置 |
| `TURNSTILE_SECRET` | Wrangler 上传成功 |
| Turnstile Hostname | 当时控制台显示数量为 0，需核对实际允许域名 |
| Origin 校验、Token 校验、限流 | 已纳入第二版后端逻辑 |
| Markdown 表格、粗体渲染 | 尚未完善 |
| 逐字流式显示 | 需要进一步在浏览器验收 |

## 十二、第二版是否依赖第一版

当前部署结构是独立 Worker：第二版使用自己的 AI binding、Assets 和 API 路由。没有证据显示它必须通过第一版 Worker 调用模型。因此，从已知架构看，第二版不依赖第一版。

如果准备删除第一版，先在项目源码、Cloudflare Routes / Custom Domains 和其他客户端配置中搜索旧版 Worker 地址，确认没有外部调用或域名路由仍指向它，再退役旧版。

## 十三、后续优化

1. **Markdown 渲染：** 支持标题、粗体、列表、表格和代码块。模型输出转 HTML 时必须进行安全过滤，不能直接把未经净化的内容写入 `innerHTML`。
2. **流式显示验收：** 在浏览器 Network 的 EventStream 中确认数据分段到达，并持续更新页面。
3. **错误提示优化：** 分别提示验证失败、令牌过期、限流、模型异常和网络错误。
4. **自定义域名：** 确保域名、Origin 白名单、CORS 和 Turnstile Hostname 配置一致。
5. **密钥管理：** Secret 只保存在 Cloudflare Worker Secrets，不放在前端文件和公开仓库。

## 附录：常用命令

```powershell
# 进入项目目录
cd "$HOME\Desktop\laviu-ai-v2"

# 查看版本
node -v
npm.cmd -v
npx.cmd -v

# 安装依赖
npm.cmd install

# Wrangler 版本与登录状态
npx.cmd wrangler --version
npx.cmd wrangler whoami

# 设备授权登录
npx.cmd wrangler login --device

# 设置服务端密钥（按提示粘贴，不要公开）
npx.cmd wrangler secret put TOKEN_SECRET
npx.cmd wrangler secret put TURNSTILE_SECRET

# 部署
npx.cmd wrangler deploy

# Turnstile 网络检查
nslookup challenges.cloudflare.com
Test-NetConnection challenges.cloudflare.com -Port 443
```

## 结语

LAVIU AI V2 从独立项目开始，完成了 Workers AI 模型接入、静态网页部署、Turnstile 配置、服务端 Secret、Token 鉴权和 API 对话链路。当天最主要的故障是后端 SSE 流的二次包装与前端解析逻辑不匹配；通过后端直接转发 AI 原始流，并让前端兼容不同文本字段，最终恢复了中文正常对话。

这份记录保留了当天能够确认的操作和故障，也对证据不足的环节作了说明，避免把推测写成已验证的事实。
