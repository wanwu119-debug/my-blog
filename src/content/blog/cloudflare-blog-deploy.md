---
title: '从零开始：用 Astro + GitHub + Cloudflare 部署我的第一个博客'
description: '一次完整的 Windows 新手部署记录，包括踩过的每一个坑和最终的解决办法。'
pubDate: '2026-12-15'
---

今天第一次自己搭了一个博客：用 Astro 生成网站，GitHub 存代码，Cloudflare 免费托管。整个过程大约一个小时，中间踩了不少坑。这篇文章把完整流程和每个坑的解决办法记下来，方便以后回看，也希望能帮到同样从零开始的人。

## 最终方案

- **Astro**：生成静态博客的框架，自带博客模板。
- **GitHub**：存放网站源码。
- **Cloudflare Workers**：免费托管，每次推送代码后自动构建并发布。
- **域名**：已经托管在 Cloudflare，后面可以一键绑定。

整套方案目前不花钱，域名除外。

## 第一步：安装 Node.js

Astro 需要 Node.js。去 nodejs.org 下载 LTS（长期支持）版，一路默认安装。装完要关掉旧的终端，重新打开一个，然后用下面的命令确认：

```
node -v
```

## 第二步：在 GitHub 新建仓库

登录 GitHub，右上角加号选 New repository，名字填 `my-blog`，选 Public，**打开 Add a README file**，然后创建。

## 第三步：生成博客模板

在 PowerShell 里进入桌面，运行：

```
npm create astro@latest my-blog -- --template blog
```

安装依赖和初始化 git 都选 Yes。

### 坑 1：PowerShell 禁止运行脚本

第一次运行时报错"在此系统上禁止运行脚本"。这是 Windows 的默认安全策略，改成只对当前用户放宽即可：

```
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### 坑 2：npm run dev 报 Cannot find native binding

启动预览时报错，提示找不到一个 Windows 原生组件。重装依赖没用，文件明明存在，但就是加载不了。最后的原因是电脑缺少 **Microsoft Visual C++ 运行库**。安装 `vc_redist.x64.exe`（微软官方下载）之后，`npm run dev` 就正常了。

判断方法：用 `Test-Path` 确认文件存在，如果文件在但仍然加载失败，多半就是缺运行库。

### 坑 3：浏览器打不开 localhost

服务器启动前后，浏览器都曾显示"localhost 拒绝连接"。排查顺序是：先确认终端里服务器还在运行，再用 `curl.exe -I http://127.0.0.1:4321/` 测试，最后检查代理或 VPN。以终端显示的地址为准。

## 第四步：把代码推送到 GitHub

### 坑 4：没有安装 Git

运行 `git` 命令时提示无法识别。去 git-scm.com 下载 Windows 版，默认选项安装，**装完要重开 PowerShell**。然后设置身份：

```
git config --global user.name "你的用户名"
git config --global user.email "你的邮箱"
```

### 坑 5：推送被拒绝

GitHub 上的仓库已经有一个 README 提交，本地是另一条独立的历史，直接推送会被拒绝（`non-fast-forward`）。需要先合并：

```
git pull origin main --allow-unrelated-histories --no-edit
```

### 坑 6：README.md 冲突

两边都有 README.md，合并时产生冲突。保留本地那份就行：

```
git checkout --ours README.md
git add README.md
git commit --no-edit
git push -u origin main
```

### 坑 7：登录回调页面打不开

推送时浏览器跳转到 GitHub 授权，授权成功后回调地址是 `127.0.0.1:某个端口`，浏览器却显示拒绝连接。这很可能是代理软件拦截了本机回调。其实授权本身通常已经成功了，回到终端看推送结果，必要时重试一次即可。

## 第五步：连接 Cloudflare

### 坑 8：证书警告

打开 Cloudflare 时浏览器提示"您的连接不是私密连接"。**不要点继续访问。** 先检查电脑时间，再关掉代理或 VPN，必要时换网络试试。解决后才登录。

### 授权 GitHub

Cloudflare 请求访问 GitHub 时，默认选的是"所有仓库"。我改成了 **Only select repositories**，只勾选 `my-blog`，权限范围更小，更安全。

### 创建项目

我进入的是 Cloudflare 新版的 Workers 创建流程，选择 GitHub 仓库后，设置如下：

- 构建命令：`npm run build`
- 部署命令：`npx wrangler deploy`

### 坑 9：构建失败，EBADPLATFORM

第一次构建在"安装依赖"阶段就失败了，日志里有 `Unsupported platform for @bruits/satteri-win32-x64-msvc`。意思是某个依赖只支持 Windows，而 Cloudflare 的构建机器是 Linux。

`package.json` 里并没有写这个包，它是 Astro 依赖的一个可选组件，出现在 Windows 上生成的 `package-lock.json` 里。我没能百分之百确认原因，但最终的解决办法有效：**不再提交 lock 文件**，让 Cloudflare 在 Linux 上自己解析依赖。

```
git rm --cached package-lock.json
Add-Content .gitignore "package-lock.json"
```

### 添加 wrangler.jsonc

静态网站需要告诉 Cloudflare 发布哪个文件夹。在项目根目录新建 `wrangler.jsonc`：

```
{
  "name": "my-blog",
  "compatibility_date": "2026-12-01",
  "assets": {
    "directory": "./dist"
  }
}
```

提交并推送之后，Cloudflare 自动重新构建，这一次五个阶段全部通过，日志里出现了 `Success: Deploy command completed` 和博客的网址。

## 结果

博客上线了，地址是 `my-blog.<账号名>.workers.dev`。以后的流程很简单：

1. 在 `src/content/blog/` 里新建或修改 Markdown 文章。
2. `git add .`、`git commit -m "..."`、`git push`。
3. 等一两分钟，Cloudflare 自动发布。

## 几点经验

- 报错时先看完整信息，关键的一行往往在中间。
- 终端窗口装完软件后一定要重开，否则认不到新命令。
- 遇到连不上的问题，先想想是不是代理、VPN 或证书在作怪。
- 授权给第三方时，尽量选最小范围。
- 每一步都先确认成功，再进行下一步，出了问题才知道卡在哪里。

下一步计划：绑定自己的域名，然后试试用 Cloudflare 的 D1 数据库做一个留言板。
