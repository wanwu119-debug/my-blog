---
title: '把 Gemini 接入企业微信：VPS 长连接机器人完整实践'
description: '用企业微信智能机器人的 WebSocket 长连接，在没有域名和备案的 VPS 上接入 Gemini，附部署步骤、踩坑和排障。'
pubDate: '2026-12-20'
---

# 把 Gemini 接入企业微信:VPS 长连接机器人完整实践

2026年12月20日 · @wanwu

## 摘要

这套方案让 VPS 主动连上企业微信智能机器人的 WebSocket 长连接,把用户消息转给 Gemini,再以流式方式把答案回给用户。它不需要域名、ICP 备案、HTTPS 证书或企业可信 IP,也不用对公网开放任何端口。

最终成果和现状:

- 服务运行在 Ubuntu 24.04 VPS 上,由 systemd 托管并开机自启,已通过企业微信认证。
- Gemini 调用已验证:密钥有效,请求返回 200。`gemini-3.6-flash` 间歇返回 503(模型繁忙),因此加了自动重试和备用模型 `gemini-3.5-flash`。
- 代码支持多轮对话(默认保留 10 轮)、群聊、语音转文字和引用消息,`/reset` 清空上下文。这些功能只在模拟的企业微信服务器上测试过(共 53 项检查通过),还没有在真实客户端里逐项验证。
- 代码和安装脚本打包在 `wecom-gemini-bot.zip` 中,包含 `install.sh`、`app/bot.py`、`deploy/wecom-gemini-bot.service`、`requirements.txt` 和 `README.md`。

还剩两件事没做:在企业微信里完成端到端验证,以及轮换聊天中泄露过的 Bot Secret 和 Gemini Key。详见文末的待办清单。

## 方案选择

最终选择智能机器人的长连接模式,因为另外两条路分别卡在封号风险和域名备案上。

| 方案 | 要求 | 结论 |
| --- | --- | --- |
| 个人微信(Hook 或协议框架) | 不需要域名,但依赖第三方框架,违反微信使用条款 | 不采用。据公开讨论,封号和限制登录的风险高,新号加机房 IP 更容易触发风控 |
| 企业微信自建应用 + 回调 URL | 需要公网域名;设置「企业可信 IP」前要先通过可信域名校验 | 放弃。校验页提示「未进行 ICP 备案」 |
| 企业微信智能机器人 · API 模式 · 长连接 | 只需 VPS 出站联网,用 Bot ID 和 Secret 认证 | 采用 |

回调版的卡点在可信域名。后台要求备案主体与企业主体相同或有关联,而我们的企业未认证,域名又是免费的 dpdns.org 子域名,无法备案。可信 IP 的设置依赖这一步,整条路走不通。VPS 的 443 端口还被 xray 占用,回调版只能退到 80 端口走 HTTP,又多一层不确定性。

长连接模式没有这些问题。机器人详情页写明:「使用 SDK 启动长连接,配置 Bot ID 和 Secret 即可连接智能机器人」。

## 架构与协议要点

机器人是 VPS 主动发起的一条出站 WebSocket 连接,不需要域名、备案、证书或开放端口。企业微信把用户消息通过这条连接推下来,程序调用 Gemini,再把回答沿同一条连接推回去。

```text
企业微信客户端
     |  用户发消息
     v
企业微信服务器  <==== wss://openws.work.weixin.qq.com ====  VPS 上的 bot.py
                          (VPS 主动出站连接)                    |
                                                                | HTTPS
                                                                v
                                                          Gemini API
```

协议帧的要点如下:

| 帧 | 方向 | 作用 |
| --- | --- | --- |
| `aibot_subscribe` | VPS 到企业微信 | 连接后第一个帧,正文带 Bot ID 和 Secret 完成认证 |
| `aibot_msg_callback` | 企业微信到 VPS | 用户消息,带一个 req\_id |
| `aibot_respond_msg` | VPS 到企业微信 | 回复,必须使用与来消息相同的 req\_id |
| `ping` | VPS 到企业微信 | 每 30 秒一次心跳,连续 2 次没有确认就重连 |
| `aibot_event_callback` | 企业微信到 VPS | 事件通知。`disconnected_event` 表示别的连接顶替了本连接 |

回复使用流式消息:先发一条「正在思考…」占位,生成过程中约每 3 秒刷新一次,结束时把 `finish` 置为 true。

几条限制决定了程序的写法:

- 每个机器人同一时间只允许一条连接,所以服务只能跑一个进程,聊天记录也因此可以放在内存里。
- 被顶替后,程序等待 300 秒再重连,避免两端互相抢连接。
- 单条流式消息约 20480 字节,程序截到 20000 字节。
- 每个会话每分钟约 30 条消息。

## 准备清单

开始前需要备齐下面五项。

| 项目 | 需要什么 | 说明 |
| --- | --- | --- |
| VPS | Ubuntu 24.04,root 或 sudo 权限 | 要能出站访问 `openws.work.weixin.qq.com` 和 `generativelanguage.googleapis.com`;所在地区要在 Gemini API 支持范围内(本例在美国) |
| 企业微信 | 一个管理员账号 | 企业未认证时后台提示「企业使用已受限」,但创建智能机器人不受影响 |
| Bot ID 和 Secret | 创建机器人后在详情页取得 | Secret 要当密码保管 |
| Gemini API Key | 在 Google AI Studio 或 Google Cloud 创建 | 本例的 Key 以 `AQ.` 开头,见排障手册 |
| 本地电脑 | 终端、浏览器、scp | 用来上传 zip 和操作企业微信后台 |

## 部署步骤

整个过程分六步:建管理员账户、创建机器人、准备 Gemini Key、运行安装脚本、看自检结果、发消息测试。下面的命令请一条一条粘贴,因为 apt 结束时会读取键盘缓冲区,连续粘贴的后续命令可能被吞掉。

### 1. 创建管理员账户(可选)

在 VPS 上用 root 或已有的 sudo 账户执行,把 `newadmin` 换成你的用户名:

```bash
sudo adduser newadmin
```

```bash
sudo usermod -aG sudo newadmin
```

```bash
groups newadmin
```

`groups` 的输出里应包含 `sudo`。

### 2. 在企业微信创建智能机器人

1. 打开企业微信管理后台,展开左侧「智能专区」,进入「智能机器人」并选择创建。
2. 创建方式选「API 模式」,不要选「普通模式」,再填写名称和简介。
3. 保存后,详情页的「配置方式」应显示「使用 SDK 启动长连接」。
4. 「可使用成员」只选自己。权限区的「去授权」不要点:本服务只转发聊天,用不到邮件、文档、微盘、通讯录等能力。
5. 在详情页记下 Bot ID 和 Secret,Secret 当密码保管。

### 3. 准备 Gemini API Key

在 Google AI Studio 或 Google Cloud 创建一把 API Key。粘贴是最容易出错的一步:安装脚本里的密钥是隐藏输入,看不到粘贴了什么。出错时可以直接用 `nano /etc/wecom-gemini-bot.env` 修改,内容是可见的。

### 4. 上传并运行安装脚本

先在本地电脑上传 zip:

```bash
scp wecom-gemini-bot.zip 用户名@VPS_IP:~
```

再在 VPS 上解压并进入目录,用 `pwd` 确认位置:

```bash
unzip wecom-gemini-bot.zip
```

```bash
cd wecom-gemini-ws
```

```bash
pwd
```

`pwd` 应显示以 `wecom-gemini-ws` 结尾的路径。当前目录里如果有别的 `install.sh`(本例的 `/root` 里就有一个无关的),不先进入项目目录就会误运行它。确认后运行:

```bash
sudo ./install.sh
```

脚本依次询问 Bot ID、Bot Secret(隐藏输入)、Gemini API Key(隐藏输入)和允许使用的 UserID(可留空)。提示是英文,因为部分终端会把中文显示成乱码。随后它会:

1. 安装 `python3-venv`。
2. 把程序部署到 `/opt/wecom-gemini-bot`,创建专用系统用户 `wecombot` 和虚拟环境,安装 `websockets` 与 `google-genai`。
3. 写入 `/etc/wecom-gemini-bot.env`,权限 600,仅 root 可读。文件已存在时保留原内容,不再询问。
4. 安装并启用 systemd 服务 `wecom-gemini-bot`。
5. 自检 Gemini 和企业微信长连接,两项都通过才启动服务。

### 5. 看自检结果

自检的两项相互独立,各自给出结果:

| 检查项 | 正常 | 常见异常 |
| --- | --- | --- |
| Gemini | `OK` | `WARNING ... busy`:Key 有效,只是模型繁忙,新版自检不判失败。`FAILED` 加 401:Key 无效或粘贴有误 |
| 企业微信长连接 | `OK: authenticated` | `errcode=853000`:Bot ID 或 Secret 不对 |

自检失败时服务不会启动。配置文件已经存在,重跑 `install.sh` 不会再询问,所以用 `nano` 改好配置后,按「运维速查」里的命令手动自检并启动。

### 6. 发消息测试

在企业微信客户端里找到机器人并发一句话。入口在本次部署中还没有验证过,找不到时先搜索机器人名称。用实时日志观察整个过程:

```bash
journalctl -u wecom-gemini-bot -f
```

正常的日志顺序是 `authenticated, waiting for messages`、`question received`,以及 Gemini 返回 `HTTP/1.1 200 OK`。服务运行时不要再执行 `bot.py --check`:它会占用机器人唯一的连接,把服务顶下线,服务要等 300 秒才自动重连,或者执行 `systemctl restart` 立即重连。

## 配置与使用

配置都放在 `/etc/wecom-gemini-bot.env`,改完执行 `systemctl restart wecom-gemini-bot` 生效。

| 变量 | 默认值 | 作用 |
| --- | --- | --- |
| `WECOM_BOT_ID`、`WECOM_BOT_SECRET` | 必填 | 机器人凭据 |
| `GEMINI_API_KEY` | 必填 | Gemini 密钥 |
| `GEMINI_MODEL` | `gemini-3.6-flash` | 主模型 |
| `GEMINI_FALLBACK_MODEL` | 空 | 备用模型。主模型遇到 429 或 5xx,重试 2 次(间隔 2 秒、5 秒)仍失败时启用 |
| `ALLOWED_USERS` | 空 | 允许使用的企业微信 UserID,逗号分隔;留空表示机器人可见范围内的所有人 |
| `SYSTEM_PROMPT` | 内置中文提示词 | 系统提示词 |
| `MAX_HISTORY_TURNS` | 10 | 保留的对话轮数 |
| `HISTORY_TTL_SECONDS` | 21600 | 闲置多久后清空上下文(6 小时) |
| `GEMINI_TIMEOUT_SECONDS` | 150 | 单次回答的总超时 |
| `LOG_LEVEL` | `INFO` | 日志级别 |

在聊天里的用法:

- 直接发文字提问,回复边生成边刷新。
- 发 `/reset`、`/new`、`重置`、`清空` 或 `新对话` 清空上下文。
- 单聊按用户、群聊按群分别保存上下文。
- 图片和文件会收到「目前只支持文字消息」;语音使用企业微信转出的文字。

备用模型这样选:先用 Key 列出可用模型,挑一个名字里没有 `preview`、`live`、`tts`、`image` 等后缀、且与主模型不同版本的 flash 型号,再用 curl 验证它能返回内容。`-latest` 别名可能指向和主模型同一个,不适合做备用。

```bash
( . /etc/wecom-gemini-bot.env; curl -s -H "x-goog-api-key: $GEMINI_API_KEY" "https://generativelanguage.googleapis.com/v1beta/models?pageSize=100" | grep '"name"' )
```

本例选了 `gemini-3.5-flash`,验证通过后追加到配置文件并重启:

```bash
echo 'GEMINI_FALLBACK_MODEL="gemini-3.5-flash"' >> /etc/wecom-gemini-bot.env
```

```bash
systemctl restart wecom-gemini-bot
```

## 排障手册

先看日志,再对照下表。日志命令是 `journalctl -u wecom-gemini-bot -n 50 --no-pager`。

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `errcode=853000`,invalid bot\_id or secret | Bot ID 或 Secret 填错,多半是隐藏输入时粘贴出错 | 用 `nano /etc/wecom-gemini-bot.env` 改成可见内容,保存后重启服务 |
| Gemini 返回 401 `ACCESS_TOKEN_TYPE_UNSUPPORTED` | Key 没有被接受。本例中重新输入同一类 `AQ.` 开头的 Key 后通过,原因未证实 | 用 `nano` 重新写入 Key;仍失败就在 AI Studio 重新生成 |
| Gemini 返回 503,high demand | 模型过载,不是额度问题,额度用完是 429 | 等一会儿重发。配置了备用模型就会自动切换 |
| Gemini 返回 429 | 请求太频繁或额度用尽 | 稍后再试,或到 Google 控制台查看额度 |
| 日志出现 Another connection ... closed by the server | 另一个进程占用了同一个机器人的连接,常见于运行了 `--check` | 停掉多余的进程。服务会在 300 秒后自动重连,或执行 `systemctl restart` |
| 发消息后日志没有任何反应 | 发消息的人不在机器人的可见成员里,或不在 `ALLOWED_USERS` 里 | 检查机器人的可见范围,以及 `ALLOWED_USERS` 的拼写 |
| 日志出现 no close frame received or sent | 网络抖动导致连接断开 | 无需处理,程序会自动重连 |
| 终端里中文显示为乱码 | 终端编码与服务器不一致 | 安装脚本提示已用英文,以日志里的英文为准 |
| 其他连接错误 | VPS 无法访问外网 | 在 VPS 上测试能否访问 `openws.work.weixin.qq.com` 和 Google API |

## 踩坑复盘

多数坑来自「先选了需要公网入口的方案」和「在终端里处理密钥」两件事。

| 问题 | 原因 | 教训 |
| --- | --- | --- |
| 回调版自建应用无法验证 | 可信域名检查提示「未进行ICP备案」,备案主体要与企业主体一致,免费二级域名无法备案;企业可信 IP 又要先通过域名验证 | 没有备案域名时直接选智能机器人长连接,它不要求任何入站地址 |
| 443 端口被占用 | VPS 上的 xray 占着 443,回调版只能退而用 80 端口 | 部署前先用 `ss -tlnp` 看端口占用 |
| 想临时起 HTTP 服务传文件 | 在 `/root` 启动 `http.server` 会把同目录下的私钥和证书一并暴露 | 不要在放着密钥的目录里起临时服务,改用 scp |
| 运行了错的 `install.sh` | `/root` 里有一个同名的无关脚本 | 先 `cd` 进项目目录,再用 `pwd` 确认 |
| 密钥粘贴失败 | 终端乱码,隐藏输入看不到粘贴结果 | 出错后用 `nano` 直接编辑配置文件 |
| 连续粘贴多条命令后部分丢失 | apt 的 needrestart 会读取键盘缓冲区 | 一次只粘贴一条命令 |
| 服务被意外踢下线 | 服务运行时执行了 `--check`,占用了唯一的连接 | 服务在跑时不要执行 `--check` |
| 先 401 后 503 | 两个是不同的问题:前者是 Key,后者是模型过载 | 按状态码分别处理,503 靠重试和备用模型解决 |

其中一次判断需要纠正:我曾误以为不用设置企业可信 IP,实际上那一步要先通过域名验证,这也是回调版走不通的原因之一。

## 安全清单

最紧迫的一条:调试时 Bot Secret 和 Gemini Key 都在聊天里明文出现过,测试完成后必须作废并重新生成。

- 轮换 Bot Secret:在机器人详情页重置 Secret。
- 轮换 Gemini Key:在 Google 重新生成,并删除旧 Key。
- 新值只写进 `/etc/wecom-gemini-bot.env`,然后执行 `systemctl restart wecom-gemini-bot`,再发一条消息确认正常。
- 配置文件权限是 600,只有 root 可读。
- 服务以专用用户 `wecombot` 运行,并启用了 NoNewPrivileges、ProtectSystem=strict、ProtectHome 和 PrivateTmp。
- 日志不记录消息内容和密钥。不要把 websockets 的日志级别调到 DEBUG,认证帧里带着 Secret,会被打印出来。
- 智能机器人默认共享创建者的权限,包括邮件、文档、微盘和通讯录。本服务一项都不用,所以不要点「去授权」。
- 用 `ALLOWED_USERS` 限定使用者。所有使用者共用同一把 Gemini Key 的额度。
- 永远不要在存放私钥的目录里启动临时 HTTP 服务。

## 运维速查、当前状态与待办

日常运维只用下面几条命令:

```bash
systemctl status wecom-gemini-bot
```

```bash
systemctl restart wecom-gemini-bot
```

```bash
journalctl -u wecom-gemini-bot -f
```

```bash
nano /etc/wecom-gemini-bot.env
```

文件位置:

| 内容 | 路径 |
| --- | --- |
| 程序 | `/opt/wecom-gemini-bot/app/bot.py` |
| 虚拟环境 | `/opt/wecom-gemini-bot/venv` |
| 配置与密钥 | `/etc/wecom-gemini-bot.env` |
| 服务定义 | `/etc/systemd/system/wecom-gemini-bot.service` |

更新程序时,解压新的 zip,把新的 `bot.py` 复制到 `/opt/wecom-gemini-bot/app/`,再重启服务。解压用 `unzip -o` 覆盖旧文件。

### 当前状态

已确认:

- 机器人认证通过,长连接建立。
- 收到过真实提问,Gemini 返回 200。
- 过载重试和备用模型已部署,备用模型 `gemini-3.5-flash` 用 curl 验证过。

尚未验证:

- 用户在企业微信里看到完整回复,包括流式刷新的效果。
- 多轮对话的上下文记忆。
- 真实 503 时备用模型的切换。
- 在企业微信客户端里找到机器人的入口。

### 待办

- [ ] 在企业微信里发消息做一次完整测试
- [ ] 轮换 Bot Secret 和 Gemini Key
- [ ] 观察一次 503 时的备用模型切换
- [ ] 按需设置 `ALLOWED_USERS`
- [ ] 找合适的时间重启 VPS,系统有待生效的内核更新,重启会短暂中断同机的 xray 等服务
- [ ] 删除不再使用的 `/root/wecom-gemini` 和 `/root/wecom-verify`

## 参考资料

- [企业微信智能机器人长连接协议(官方文档)](https://developer.work.weixin.qq.com/document/path/101463)
- `@wecom/aibot-node-sdk`,官方的 Node.js SDK,发布在 npm
- [Gemini API returns 401 ACCESS\_TOKEN\_TYPE\_UNSUPPORTED for an account-bound AQ authorization key](https://discuss.ai.google.dev/t/gemini-api-returns-401-access-token-type-unsupported-for-an-account-bound-aq-authorization-key/199779)
- [AI Studio generates AQ key instead of AIzaSy key](https://discuss.ai.google.dev/t/ai-studio-generates-aq-key-instead-of-aizasy-key-google-genai-sdk-returns-access-token-type-unsupported/187266)
