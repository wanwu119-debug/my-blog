---
title: 'Cloudflare Browser RDP 部署操作文档'
description: 'Cloudflare 浏览器 RDP 的部署步骤记录'
pubDate: 2026-12-16
---

# 使用 Cloudflare Tunnel + Access 实现 Windows 浏览器远程桌面（RDP）

> 本文记录通过 Cloudflare Tunnel、Cloudflare Access 和 Browser-based
> RDP，在浏览器中安全连接 Windows 远程桌面的完整配置过程。
>
> **安全说明：** 本文中的域名、邮箱、主机名、IP 地址、Tunnel 名称和网络
> ID
> 均已替换为示例值。请勿将真实基础设施信息、访问令牌、密码或私有密钥发布到公开博客。

## 1. 实现效果与架构

完成配置后，用户可以通过浏览器访问 Windows 桌面：

-   使用 Cloudflare Access 邮箱一次性验证码验证身份。
-   通过 Cloudflare Tunnel 转发到内网 Windows 主机。
-   不需要在访问端安装传统 RDP 客户端或 Cloudflare One Client。
-   不需要将 Windows 的 RDP 端口直接暴露到公网。
-   Windows 仍使用自己的账户密码进行系统登录。

架构示意：

``` text
用户浏览器
    |
    | HTTPS
    v
rdp.example.com
    |
Cloudflare Access（身份验证与访问策略）
    |
Cloudflare Tunnel
    |
Windows 内网主机：192.0.2.10:3389（示例地址）
```

> `192.0.2.10`
> 属于文档示例地址段，仅用于说明。实际部署时应替换为自己的内网 IP。

## 2. 示例环境参数

  项目                  示例值
  --------------------- -------------------------------------------------
  Cloudflare 管理域名   `example.com`
  RDP 公共主机名        `rdp.example.com`
  Windows 主机名        `WIN-RDP-01`
  Windows 内网 IPv4     `192.0.2.10`（文档示例地址）
  RDP 端口              `3389`
  Tunnel 名称           `tunnel-rdp-example`
  虚拟网络              `default`
  Access 应用名称       `rdp`
  Access 策略名称       `rdp-allow-users`
  Access 登录邮箱       `admin@example.com`（示例邮箱）
  Team Domain           `example-team.cloudflareaccess.com`（示例域名）
  VNET ID               `<VNET_ID>`（部署时使用实际 ID）

**注意：** `192.0.2.0/24`
是专门用于文档示例的地址段，不是实际内网地址。`example.com` 和
`example-team.cloudflareaccess.com` 也仅为示例。

## 3. 准备 Windows 远程桌面

首先确认 Windows 主机本身支持并已启用远程桌面。

1.  打开 Windows「设置」。
2.  进入「系统 → 远程桌面」。
3.  开启远程桌面。
4.  确认需要远程登录的账户具有相应权限。
5.  确认 Windows 防火墙允许远程桌面连接。
6.  在局域网内先使用 Windows 远程桌面客户端测试连接。

在 Windows CMD 中查看主机名：

``` cmd
hostname
```

查看当前登录账户：

``` cmd
whoami
```

确认 Windows 本机 RDP 可以正常连接后，再配置 Cloudflare。

## 4. 创建并运行 Cloudflare Tunnel

登录 Cloudflare Zero Trust 管理后台，进入 Tunnel 管理页面，创建一个
Tunnel。

示例名称：

``` text
tunnel-rdp-example
```

按照 Cloudflare 页面提供的安装命令，在能够访问 Windows
内网的设备或网关上安装并运行 Tunnel Connector。

确认 Tunnel 状态为 Healthy / Connected。

> Tunnel 应运行在能够访问目标 Windows 主机的网络环境中。不要将真实
> Tunnel Token 发布到博客、截图或代码仓库。

## 5. 添加 Tunnel CIDR 路由

在 Zero Trust 中进入网络路由管理页面，添加目标主机的 `/32` 路由。

示例：

  配置项            示例值
  ----------------- ----------------------
  CIDR              `192.0.2.10/32`
  Virtual Network   `default`
  Tunnel            `tunnel-rdp-example`
  描述              `RDP-WIN-RDP-01`

`/32` 表示只匹配一个 IPv4 地址。

实际部署时，将示例 IP 替换为 Windows 主机真实的内网
IP，并确保该路由关联到正确的 Tunnel 和虚拟网络。

## 6. 创建 Infrastructure Target

进入 Cloudflare Zero Trust 的 **Access controls →
Targets**（界面名称可能随版本调整），创建基础设施目标。

示例配置：

  配置项            示例值
  ----------------- ------------------------------
  Target 名称       `WIN-RDP-01`
  IPv4              `192.0.2.10`（文档示例地址）
  Virtual Network   `default`
  IPv6              留空（本示例仅使用 IPv4）

保存后检查目标是否出现在 Targets 列表中。

## 7. 创建 Access 自托管应用

进入 **Access → Applications**，添加自托管应用（Self-hosted）。

示例配置：

  配置项       示例值
  ------------ -------------------
  应用名称     `rdp`
  公共主机名   `rdp.example.com`

为应用添加 Allow 策略。

示例策略：

  配置项     示例值
  ---------- ---------------------------------
  策略名称   `rdp-allow-users`
  Action     `Allow`
  Include    `Emails`
  邮箱       `admin@example.com`（示例邮箱）

请将示例邮箱替换为实际获准访问的用户邮箱。遵循最小权限原则，只允许确实需要远程访问的账户。

## 8. 启用 Browser-based RDP

打开刚才创建的 `rdp` 应用，进入目标和浏览器渲染设置。

启用类似以下选项：

``` text
允许通过基于浏览器的 RDP、SSH 或 VNC 会话进行访问
```

选择协议：

``` text
RDP
```

设置目标条件：

  配置项            示例值
  ----------------- --------------
  匹配方式          Include
  Target hostname   `WIN-RDP-01`
  Port              `3389`

保存配置，并返回应用列表，确认应用显示为 Browser RDP / 浏览器 RDP。

如果 RDP 选项不可用，请先核对应用类型、目标配置和 Cloudflare
当前文档要求，不要重复创建 Tunnel 或随意修改 DNS。

## 9. 配置 DNS

进入 Cloudflare DNS 管理页面，为 RDP 公共主机名创建记录。

Cloudflare Browser-based RDP 文档列出了可用的代理 DNS
记录方式。按当前官方文档配置 A、AAAA 或 CNAME 记录，并确保代理状态为
**Proxied（橙色云朵）**。

官方 Browser-based RDP 文档中的 A 记录示例为：

  Type   Name    Content       Proxy
  ------ ------- ------------- ---------
  A      `rdp`   `240.0.0.0`   Proxied

也可以按照官方文档选择支持的其他记录类型。

注意：

-   不要将公共 DNS 记录直接指向 `192.168.x.x`、`10.x.x.x`
    等私有内网地址。
-   不要将 RDP 公共主机名设置为 DNS-only。
-   避免同名冲突的 A、AAAA、CNAME 记录。
-   DNS 配置应以 Cloudflare 当前 Browser-based RDP 官方文档为准。

## 10. 配置 App Launcher（可选）

如果希望用户通过 Cloudflare App Launcher 查看已分配的应用，可以在 Zero
Trust 的 App Launcher 页面配置访问策略。

将适当的 Allow 策略添加到 App Launcher
策略列表，并确认目标用户有权访问该应用。

Team Domain 示例：

``` text
example-team.cloudflareaccess.com
```

App Launcher 示例地址：

``` text
https://example-team.cloudflareaccess.com
```

以上域名为示例。实际 Team Domain 可在 Cloudflare Zero Trust
的团队/账户设置中查看。

也可以使用 Browser-based RDP 专用会话路径直接访问，具体格式见下一节。

## 11. 使用浏览器连接 Windows

Browser-based RDP 的专用路径格式如下：

``` text
https://rdp.example.com/rdp/<VNET_ID>/<TARGET_IP>/<PORT>
```

示例（其中 IP、域名和 VNET ID 均为占位示例）：

``` text
https://rdp.example.com/rdp/<VNET_ID>/192.0.2.10/3389
```

其中：

-   `rdp.example.com`：RDP 公共主机名。
-   `<VNET_ID>`：目标所属虚拟网络的 ID；请替换为实际值。
-   `192.0.2.10`：目标 Windows 主机 IP 示例。
-   `3389`：Windows RDP 端口。

连接流程：

1.  在浏览器中打开专用 RDP 会话地址。
2.  按提示完成 Cloudflare Access 身份验证。
3.  如果使用 One-time PIN，输入发送到授权邮箱的一次性验证码。
4.  等待浏览器 RDP 登录界面出现。
5.  输入 Windows 主机的用户名和密码。
6.  登录成功后即可在浏览器中操作 Windows 桌面。

**重要：** Cloudflare 邮箱验证码只用于 Access 身份验证。RDP 页面要求的是
Windows 系统账户凭据，不是 Cloudflare 邮箱验证码。Windows Hello PIN
通常不能代替 Windows 账户密码。

## 12. 常见问题排查

### 12.1 Error 1002：DNS points to local or disallowed IP

通常需要检查 DNS 记录：

-   记录类型和 Content 是否符合 Cloudflare Browser-based RDP 要求。
-   是否开启 Proxied（橙色云朵）。
-   是否存在同名冲突记录。
-   是否误将公共主机名指向私有内网 IP。

### 12.2 Error 522：Connection timed out

不要仅凭 522 就认定是 Windows RDP 服务故障。按顺序检查：

1.  DNS 记录是否正确且开启代理。
2.  Tunnel Connector 是否在线。
3.  CIDR 路由是否关联正确的 Tunnel 和 Virtual Network。
4.  Tunnel 所在网络是否能够访问目标 Windows IP。
5.  Windows RDP 服务和防火墙是否允许来自 Tunnel 所在网络的连接。
6.  Access 应用是否正确启用了 Browser-based RDP。

直接打开域名根路径不一定会进入 RDP 会话。应使用 App Launcher
或正确的专用 RDP 会话路径进行测试。

### 12.3 浏览器渲染中的 RDP 选项不可选

检查：

-   应用是否为支持的自托管应用配置。
-   是否启用了浏览器渲染。
-   是否创建了 Infrastructure Target。
-   目标主机名是否与目标配置一致。
-   目标条件是否指定了 RDP 和正确端口。

### 12.4 RDP 登录界面出现，但登录失败

检查：

-   Windows 用户名是否正确。
-   是否输入 Windows 账户密码，而不是 Cloudflare 邮箱验证码。
-   账户是否具有远程登录权限。
-   Windows 主机是否允许远程桌面登录。

可以在 Windows CMD 中执行：

``` cmd
whoami
```

查看当前账户名称。不要将密码发送给他人或写入公开文档。

## 13. 安全建议

-   不要将 Windows TCP 3389 端口直接暴露到公网。
-   不要公开 Tunnel Token、API Token、私钥或账户密码。
-   Access 策略只允许必要的邮箱或身份组。
-   为 Cloudflare 账户启用强身份验证。
-   Windows 使用强密码，并限制允许远程登录的用户。
-   定期检查 Cloudflare Access 审计日志和 Tunnel 状态。
-   博客截图发布前，遮挡真实邮箱、域名、IP、账户 ID、Tunnel ID
    和其他可识别信息。

## 14. 官方文档

-   [Cloudflare Browser-based
    RDP](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/use-cases/rdp/rdp-browser/)
-   [Cloudflare Tunnel
    文档](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)
-   [Cloudflare Access
    文档](https://developers.cloudflare.com/cloudflare-one/access-controls/)
-   [Cloudflare App Launcher
    文档](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/app-launcher/)

## 15. 部署结果

完成配置并通过测试后，应达到以下结果：

  检查项目                预期结果
  ----------------------- ----------------------------
  Cloudflare Tunnel       Connected / Healthy
  CIDR 路由               指向正确 Tunnel
  Infrastructure Target   IP 与 Virtual Network 正确
  Access 应用             已创建并配置 Allow 策略
  Browser-based RDP       已启用
  DNS                     代理状态开启
  浏览器 RDP 登录界面     可以正常打开
  Windows 身份验证        使用 Windows 账户成功登录

**总结：** Cloudflare Tunnel + Access + Browser-based RDP
可以让授权用户通过浏览器访问内网 Windows 桌面。Cloudflare Access
负责访问身份验证，Tunnel 负责连接转发，Windows
仍负责最终的系统账户认证。
