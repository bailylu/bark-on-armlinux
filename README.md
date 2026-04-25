# Bark Server 部署指南（ARM Linux + Cloudflare Tunnel）

在玩客云 / 随身WiFi 等 ARM Linux 设备上部署 Bark 推送服务，并通过 Cloudflare Tunnel 暴露到公网。

## 环境要求

- ARM Linux 设备（armv7 / armv8 均可）
- Debian / Armbian 系统
- 能访问互联网（国内网络用代理下载）

## 第一步：安装 bark-server

```bash
# 创建目录
mkdir -p /opt/bark-server/data
cd /opt/bark-server

# 下载二进制（armv7 用此链接，armv8 替换为 bark-server_linux_armv8）
# 国内用 ghfast.top 代理加速
curl -L 'https://ghfast.top/https://github.com/Finb/bark-server/releases/download/v2.3.4/bark-server_linux_armv7' -o bark-server
chmod +x bark-server

# 验证
./bark-server --version
```

## 第二步：配置 systemd 服务（开机自启）

```bash
cat > /etc/systemd/system/bark-server.service << 'SERVICE'
[Unit]
Description=Bark Server
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/bark-server
ExecStart=/opt/bark-server/bark-server -addr 0.0.0.0:8080 -data /opt/bark-server/data
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
SERVICE

systemctl daemon-reload
systemctl enable bark-server
systemctl start bark-server
systemctl status bark-server
```

## 第三步：安装 cloudflared

国内设备直接下载 GitHub 很慢，建议先在本机下载再 scp 传过去：

```bash
# 本机下载（Mac / Linux）
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm -o cloudflared-linux-arm

# 传到设备（替换 IP）
scp cloudflared-linux-arm root@192.168.x.x:/usr/local/bin/cloudflared

# 设备上执行
chmod +x /usr/local/bin/cloudflared
cloudflared --version
```

## 第四步：创建 Cloudflare Tunnel

1. 打开 [one.dash.cloudflare.com](https://one.dash.cloudflare.com)
2. 左侧 **Networks → Tunnels → Create a tunnel**
3. 选择 **Cloudflared**，取个名字（如 `homelab`）
4. 下一步页面复制 Token（形如 `eyJhI...`）

## 第五步：配置 cloudflared systemd 服务

```bash
cat > /etc/systemd/system/cloudflared.service << 'SERVICE'
[Unit]
Description=Cloudflare Tunnel
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/cloudflared tunnel run --token 你的TOKEN
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
SERVICE

systemctl daemon-reload
systemctl enable cloudflared
systemctl start cloudflared
systemctl status cloudflared
```

## 第六步：配置域名路由

回到 Cloudflare Tunnel 控制台，点 **Route tunnel**，填写：

| 字段 | 值 |
|------|-----|
| Subdomain | `bark` |
| Domain | 你的域名 |
| Path | 留空 |
| Type | `HTTP` |
| URL | `localhost:8080` |

保存后访问 `https://bark.你的域名` 即可。

## Bark App 配置

在 iPhone 上打开 Bark App → 右上角添加服务器 → 填入 `https://bark.你的域名`

## 注意事项

- **国内网络**：`cloudflared tunnel run --token` 方式无需证书认证，直接出站连 Cloudflare 边缘节点，不受 GFW 影响
- **避免使用 `cloudflared tunnel login`**：国内 `login.cloudflareaccess.org` 回调会被 reset
- **下载加速**：GitHub 文件在国内可用 `ghfast.top` 代理
- **armv7 vs armv8**：`uname -m` 输出 `armv7l` 用 armv7 版，`aarch64` 用 armv8 版
