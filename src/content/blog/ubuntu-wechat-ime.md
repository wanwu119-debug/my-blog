---
title: '解决 Ubuntu Wayland 下微信打字没有候选框'
description: 'Ubuntu Wayland 会话中微信中文输入不显示候选词的排查与修复'
pubDate: 2026-12-17
---

# 解决 Ubuntu Wayland 下微信打字没有候选框

在 Ubuntu 的 Wayland 会话里，我的微信打中文时看不到候选词。让微信以 X11 兼容模式（XWayland）启动并指定 IBus 后，问题解决。

## 问题现象与环境

在微信输入框里打拼音时，没有可供选择的候选词列表。

- 电脑：ThinkPad X1 Carbon Gen 9
- 系统：Ubuntu，Wayland 会话
- 输入法：IBus + libpinyin
- 微信：Linux 版，启动命令为 `/usr/bin/wechat`

## 排查与临时验证

先确认会话类型和正在运行的输入法：

```bash
echo $XDG_SESSION_TYPE; echo $XMODIFIERS; pgrep -a 'fcitx|ibus'
```

我的结果是 `wayland`、`@im=ibus`，并且 `ibus-daemon` 和 `ibus-engine-libpinyin` 都在运行。

然后完全退出微信，从终端带环境变量重新启动：

```bash
pkill -i wechat; sleep 2; QT_QPA_PLATFORM=xcb QT_IM_MODULE=ibus GTK_IM_MODULE=ibus XMODIFIERS=@im=ibus wechat
```

按 `Super+空格` 切到中文，输入 `nihao`，候选框出现了。其中 `QT_QPA_PLATFORM=xcb` 让 Qt 程序走 X11，其余变量指定使用 IBus。

## 永久修改启动图标

把系统的启动文件复制到用户目录，再在 `Exec=` 行前加上环境变量。系统原文件保持不变。

```bash
f=$(grep -lE '^Exec=([^ ]*/)?wechat( |$)' /usr/share/applications/*.desktop | head -n1)
if [ -n "$f" ]; then
  mkdir -p ~/.local/share/applications
  t=~/.local/share/applications/$(basename "$f")
  cp "$f" "$t"
  sed -i 's|^Exec=|Exec=env QT_QPA_PLATFORM=xcb QT_IM_MODULE=ibus GTK_IM_MODULE=ibus XMODIFIERS=@im=ibus |' "$t"
  echo "$t"; grep '^Exec=' "$t"
else
  echo "没找到微信的启动文件"
fi
```

正确的输出如下：

```
Exec=env QT_QPA_PLATFORM=xcb QT_IM_MODULE=ibus GTK_IM_MODULE=ibus XMODIFIERS=@im=ibus /usr/bin/wechat %U
```

完全退出微信，再从应用菜单点图标打开即可。

## 注意事项与撤销

- **别匹配错文件**：只搜 `wechat` 会匹配到小程序组件 `WeChatAppEx`。我第一次就改错了，所以上面的命令只匹配主程序。
- **显示效果**：XWayland 模式在高分屏缩放下，界面可能发虚。
- **点图标仍无效**：注销后重新登录再试。
- **开机自启动**：自启动项是单独的文件，可能需要同样修改。

撤销修改只需删除用户目录里的副本：

```bash
rm ~/.local/share/applications/wechat.desktop
```
