---
title: "在 Windows 上用 WSL 安装 Fedora 和 Debian"
description: "安装两个发行版、测试图形界面、查看网络的记录"
pubDate: "2026-12-16"
---

这篇记录了我用 WSL 安装两个 Linux 发行版、测试图形界面和查看网络的过程。

## 一、查看可安装的发行版

```powershell
wsl --list --online
```

怎么选：

| 需求 | 推荐 |
|---|---|
| 新手、一般开发 | Ubuntu 24.04 LTS |
| 简洁稳定 | Debian |
| 体验较新的软件 | Fedora、Arch Linux |
| 对应 RHEL 系服务器 | AlmaLinux |
| 安全测试学习 | Kali Linux |

我最后装了 Fedora 45 和 Debian。

## 二、更新 WSL

WSL 自带的 WSLg 可以直接运行 Linux 图形程序。需要 Windows 11，或 Windows 10 21H2 及以上，并使用 WSL 2。

```powershell
wsl --update
```

```powershell
wsl --shutdown
```

`wsl --shutdown` 执行后没有输出是正常的。

## 三、安装 Fedora 45

```powershell
wsl --install -d FedoraLinux-45
```

按提示创建用户名。默认用户使用 `sudo` 不需要密码，如需设置密码（把“用户名”换成你的）：

```bash
sudo passwd 用户名
```

进入系统后默认在 Windows 用户目录（`/mnt/c/...`），建议切回 Linux 主目录：

```bash
cd ~
```

更新系统：

```bash
sudo dnf upgrade -y
```

安装图形测试程序和中文字体：

```bash
sudo dnf install -y xeyes google-noto-sans-cjk-fonts
```

```bash
xeyes
```

出现两只小眼睛，说明图形界面正常。按 `Ctrl + C` 退出。

## 四、安装 Debian

两个发行版可以同时安装，文件、软件和用户互相独立。

```powershell
wsl --install -d Debian
```

Debian 会要求设置密码，之后使用 `sudo` 时需要输入。

```bash
sudo apt update && sudo apt upgrade -y
```

```bash
sudo apt install -y x11-apps fonts-noto-cjk
```

```bash
xeyes
```

## 五、管理多个系统

查看已安装的系统：

```powershell
wsl -l -v
```

进入指定系统：

```powershell
wsl -d FedoraLinux-45
```

```powershell
wsl -d Debian
```

设置默认系统：

```powershell
wsl --set-default Debian
```

注意：`wsl --unregister 名称` 会删除该系统的全部数据，无法恢复。

## 六、网络

```bash
ip add
```

两个系统看到的 IP 和 MAC 地址相同，因为 WSL 2 的发行版共用一套网络，所以不能同时占用同一个端口。

- Windows 访问 WSL 里的服务，一般用 `localhost:端口号`。
- 默认是 NAT 网络，局域网其他设备不能直接访问。

如需局域网访问，Windows 11 22H2 及以上可以开启镜像网络。在 Windows 用户目录的 `.wslconfig` 中写入：

```ini
[wsl2]
networkingMode=mirrored
```

然后执行 `wsl --shutdown` 再重新进入。必要时在防火墙中放行端口。
