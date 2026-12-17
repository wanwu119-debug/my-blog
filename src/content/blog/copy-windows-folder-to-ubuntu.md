---
title: '从 Windows 复制文件夹到 Ubuntu 的几种方法'
description: '已知 Windows 的 IP、用户名和密码时，把文件夹复制到 Ubuntu 的六种方法'
pubDate: 2026-12-16
---




只要知道 Windows 的 IP 地址、用户名和密码，并且两台电脑网络互通，就能把文件夹复制到 Ubuntu。下面介绍几种方法。命令中的 `IP`、`用户名`、`共享名` 等请换成你自己的。

## 怎么选

| 场景 | 推荐方法 |
| --- | --- |
| 局域网内传大文件夹 | SMB 文件共享 |
| 习惯用命令行 | scp |
| 想用图形界面 | 远程桌面或 LocalSend |
| 临时传一次 | Python 网页服务 |
| 两台电脑不在同一网络 | 网盘或 Tailscale |

## 方法一：SMB 文件共享

先在 Windows 上右键文件夹，选择“属性 → 共享 → 高级共享”，勾选“共享此文件夹”，并确认你的账户有读取权限。

图形界面：在 Ubuntu 打开“文件”，进入“其他位置”（新版本是“网络”），连接到 `smb://IP/共享名`，登录后直接复制。

命令行：

```bash
sudo apt install cifs-utils
sudo mkdir -p /mnt/win
sudo mount -t cifs //IP/共享名 /mnt/win -o username=用户名,uid=$(id -u),gid=$(id -g)
cp -rv /mnt/win ~/win_backup
sudo umount /mnt/win
```

不知道共享名时，可以这样查看：

```bash
sudo apt install smbclient
smbclient -L //IP -U 用户名
```

## 方法二：scp

在 Windows 的管理员 PowerShell 中安装并启动 OpenSSH 服务器：

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
```

然后在 Ubuntu 上执行：

```bash
scp -r "用户名@IP:C:/Users/用户名/Desktop/文件夹" ~/
```

## 方法三：远程桌面（RDP）

Windows 需要先开启远程桌面，家庭版不支持被远程连接。在 Ubuntu 上用 Remmina 连接，并在连接设置中指定一个“共享文件夹”。登录后，在 Windows 的“此电脑”里找到它，把要复制的文件夹拖进去。

## 方法四：从 Windows 推送到 Ubuntu

如果能直接操作 Windows 电脑，可以反方向传。先在 Ubuntu 上安装 SSH 服务：

```bash
sudo apt install openssh-server
```

再在 Windows 的 PowerShell 中执行，这里用的是 Ubuntu 的用户名和密码：

```powershell
scp -r "C:\要复制的文件夹" ubuntu用户名@ubuntu的IP:~/
```

也可以用图形工具 WinSCP，协议选 SFTP。

## 方法五：Python 临时网页服务

适用于装了 Python 的 Windows。把文件夹压缩成 zip，单独放进一个目录，在该目录中执行：

```powershell
python -m http.server 8000
```

在 Ubuntu 上下载：

```bash
wget http://Windows的IP:8000/文件夹.zip
```

这个服务没有密码保护，只应在可信的局域网中使用，传完按 Ctrl+C 关闭。

## 方法六：传输工具或网盘

两台电脑都装上 LocalSend，即可在局域网内互传文件夹，不需要账户密码。不在同一网络时，可以用网盘，或先用 Tailscale 组网，再用上面的方法。需要反复同步时，可以考虑 Syncthing 或 `rsync`。

## 常见问题

- **密码不对**：要用账户密码，不是开机 PIN 码。微软账户的用户名一般是邮箱。
- **连不上**：检查网络是否互通，并在 Windows 防火墙中放行相应服务。Windows 默认可能不回应 `ping`，ping 不通不一定代表网络有问题。
