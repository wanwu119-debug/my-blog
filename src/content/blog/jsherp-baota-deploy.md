---
title: '宝塔面板部署管伊佳ERP实录'
description: '在 CentOS 上用宝塔面板部署管伊佳ERP（jshERP）的步骤、踩坑记录与安全建议'
pubDate: 2026-12-29
---

在一台 4GB 内存的 CentOS 服务器上，用宝塔面板可以和原有进销存系统并行部署管伊佳ERP（jshERP）。本文记录实际过程和遇到的问题，IP、密码等信息均已脱敏。

## 环境

| 项目 | 版本或配置 |
| --- | --- |
| 系统 | CentOS（如为 CentOS 7，已停止维护） |
| 内存 / 根分区可用 | 3.7GB / 45GB |
| 数据库 | MySQL 5.7.44（沿用，未升级） |
| 运行环境 | OpenJDK 1.8、Redis、Nginx |
| ERP | 管伊佳ERP V3.6 |

## 部署步骤

开始前先备份现有的数据库和网站。

### 1. 下载源码和工具

```bash
yum install -y java-1.8.0-openjdk-devel git unzip
cd /opt
git clone --depth 1 https://gitee.com/jishenghua/JSH_ERP.git jsh-src
curl -fLO https://archive.apache.org/dist/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.tar.gz
tar xzf apache-maven-3.9.9-bin.tar.gz
```

### 2. 编译后端

```bash
cat > /opt/settings.xml <<'EOF'
<settings><mirrors><mirror>
<id>aliyun</id><mirrorOf>central</mirrorOf>
<url>https://maven.aliyun.com/repository/public</url>
</mirror></mirrors></settings>
EOF
cd /opt/jsh-src/jshERP-boot
/opt/apache-maven-3.9.9/bin/mvn -s /opt/settings.xml clean package -DskipTests
unzip dist/jshERP-bin.zip -d /opt/
mkdir -p /opt/jshERP/{upload,export,logs} /opt/tmp/tomcat
```

### 3. 编译前端

前端在另一台装有 Node 22 的机器上编译，服务器不用装 Node。

```bash
cd jshERP-web
npm install --legacy-peer-deps
NODE_OPTIONS=--openssl-legacy-provider npm run build
```

把 `dist` 目录里的文件上传到服务器的 `/www/jshERP/jshERP-web/`。

### 4. 数据库和 Redis

在宝塔新建数据库 `jsh_erp`（用户名同名），然后导入：

```bash
mysql -u jsh_erp -p jsh_erp < /opt/jsh-src/jshERP-boot/docs/jsh_erp.sql
```

在宝塔安装 Redis，设置 `requirepass` 并重启。再修改 `/opt/jshERP/config/application.yml` 里的数据库用户名、数据库密码和 Redis 密码。

### 5. 注册系统服务

```bash
cat > /etc/systemd/system/jsherp.service <<'EOF'
[Unit]
Description=jshERP
After=network.target

[Service]
WorkingDirectory=/opt/jshERP
ExecStart=/usr/bin/java -Xms256m -Xmx1g -Dlogs.home=/opt/jshERP/logs -jar lib/jshERP.jar --spring.config.location=file:/opt/jshERP/config/
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable --now jsherp
ss -lntp | grep 9999
```

### 6. 配置 Nginx

在宝塔添加纯静态站点（端口 8088，根目录 `/www/jshERP/jshERP-web`），并加入：

```nginx
location ^~ /jshERP-boot/ {
    proxy_pass http://127.0.0.1:9999/jshERP-boot/;
    proxy_set_header Host $host:$server_port;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    client_max_body_size 10m;
}
location / {
    try_files $uri $uri/ /index.html;
}
```

执行 `nginx -t && nginx -s reload`，浏览器访问 `http://<服务器IP>:8088` 即可看到登录页。

## 踩坑记录

- **服务显示 running，但端口没监听。** `systemctl status` 的运行时间一直很短，说明服务在反复重启。要用 `ss -lntp` 和 `journalctl -u jsherp` 确认。
- **`Access denied for user 'root'`。** 配置文件里的数据库用户名还是默认的 `root`，改成 `jsh_erp` 并填对密码后启动成功。
- **Redis 状态异常。** 原因是服务器根本没装 Redis，在宝塔安装即可。
- **Nginx 的 `^~` 不能省。** 否则宝塔默认的图片缓存规则会拦截后端返回的图片请求。

## 安全建议

- 立即修改默认账号 `jsh` 和 `admin` 的默认密码。
- 不要把 8088、9999、3306、6379 端口暴露到公网，远程访问走 VPN。
- 每天备份 `jsh_erp` 数据库和 `/opt/jshERP/upload`，并另存到别的机器。

项目主页：[jshERP](https://github.com/jishenghua/jshERP)
