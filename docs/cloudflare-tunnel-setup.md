# OpenClaw Dashboard 远程 HTTPS 访问配置指南

> 使用 Cloudflare Tunnel 实现安全、稳定的远程访问，无需 SSH 隧道。

---

## 1. 环境信息

| 项目 | 说明 |
|------|------|
| 服务器 OS | OpenCloudOS / CentOS / RHEL 等 |
| 服务器 IP | `<YOUR_SERVER_IP>` |
| OpenClaw Dashboard 端口 | `18789` |
| 目标访问地址 | `https://<YOUR_SUBDOMAIN>.<YOUR_DOMAIN>` |

---

## 2. 安装 Cloudflared

### 2.1 下载安装包

```bash
# RPM 系统 (CentOS/RHEL/OpenCloudOS)
curl -L --output /tmp/cloudflared.rpm \
  https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-x86_64.rpm

# 安装
rpm -i /tmp/cloudflared.rpm
# 或
yum install -y /tmp/cloudflared.rpm

# Debian/Ubuntu 系统使用 .deb 包
curl -L --output /tmp/cloudflared.deb \
  https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
dpkg -i /tmp/cloudflared.deb
```

### 2.2 验证安装

```bash
cloudflared --version
# 输出示例: cloudflared version 2026.2.0
```

---

## 3. 登录 Cloudflare 并授权

```bash
cloudflared tunnel login
```

**操作流程：**
1. 命令会输出一个 URL，类似：`https://dash.cloudflare.com/argotunnel?...`
2. 在本地浏览器打开该链接
3. 登录 Cloudflare 账号
4. 选择一个域名（如 `yourdomain.com`）
5. 授权成功后，服务器会生成证书文件

**生成的证书位置：**
```
~/.cloudflared/cert.pem
```

---

## 4. 创建隧道

```bash
cloudflared tunnel create openclaw
```

**输出示例：**
```
Tunnel credentials written to ~/.cloudflared/<TUNNEL_ID>.json
Created tunnel openclaw with id <TUNNEL_ID>
```

**记录以下信息：**
- Tunnel ID: `<TUNNEL_ID>`
- Credentials 文件路径: `~/.cloudflared/<TUNNEL_ID>.json`

---

## 5. 配置 DNS 路由

### 5.1 创建子域名指向隧道

```bash
cloudflared tunnel route dns openclaw <YOUR_SUBDOMAIN>.<YOUR_DOMAIN>
```

**示例：**
```bash
cloudflared tunnel route dns openclaw oc.example.com
```

**输出：**
```
Added CNAME <YOUR_SUBDOMAIN>.<YOUR_DOMAIN> which will route to this tunnel
```

### 5.2 验证 DNS 记录

```bash
nslookup <YOUR_SUBDOMAIN>.<YOUR_DOMAIN>
```

应返回 Cloudflare 的 IP 地址。

---

## 6. 配置隧道 Ingress

### 6.1 创建配置文件

**配置文件路径：** `/etc/cloudflared/config.yml`

```yaml
tunnel: <TUNNEL_ID>
credentials-file: /root/.cloudflared/<TUNNEL_ID>.json

ingress:
  - hostname: <YOUR_SUBDOMAIN>.<YOUR_DOMAIN>
    service: http://localhost:18789
  - service: http_status:404
```

### 6.2 配置文件说明

| 字段 | 说明 |
|------|------|
| `tunnel` | Tunnel ID |
| `credentials-file` | 凭证文件绝对路径 |
| `hostname` | 你的子域名 |
| `service` | 本地服务地址 |

---

## 7. 安装系统服务并启动

### 7.1 安装 Systemd 服务

```bash
cloudflared service install
```

**输出：**
```
Linux service for cloudflared installed successfully
```

### 7.2 启动并设置开机自启

```bash
systemctl start cloudflared
systemctl enable cloudflared
```

### 7.3 验证运行状态

```bash
systemctl status cloudflared
```

应显示 `Active: active (running)`。

---

## 8. 常见问题及修复

### ❌ 问题 1：HTTP 能访问，HTTPS 无法访问（SSL 握手失败）

**现象：**
```
error:0A000410:SSL routines::sslv3 alert handshake failure
```

**原因：**
- 子域名层级太深（如 `sub.sub.sub.domain.com`）
- Cloudflare Universal SSL 证书不覆盖深层子域名

**修复：**
使用简短的子域名：
```bash
# 推荐
oc.example.com

# 不推荐（层级太深）
deep.sub.level.example.com
```

---

### ❌ 问题 2：配置文件路径不一致

**现象：**
- 修改了 `~/.cloudflared/config.yml` 但配置未生效
- 服务使用的是 `/etc/cloudflared/config.yml`

**修复：**
确保配置文件在正确的位置：
```bash
# 检查服务使用的配置文件
systemctl cat cloudflared | grep config

# 通常位于
/etc/cloudflared/config.yml

# 同步配置
cp ~/.cloudflared/config.yml /etc/cloudflared/config.yml
systemctl restart cloudflared
```

---

### ❌ 问题 3：Control UI 提示 "unauthorized: gateway token mismatch"

**现象：**
通过远程地址访问时提示 Token 不匹配。

**修复方法 1 - 使用带 Token 的 URL：**
```bash
openclaw dashboard --no-open
```
复制输出的带 `#token=` 的完整 URL，将 `127.0.0.1:18789` 替换为你的域名。

**修复方法 2 - 批准设备：**
```bash
# 查看待批准设备
openclaw devices list

# 批准指定设备
openclaw devices approve <REQUEST_ID>
```

**修复方法 3 - 允许不安全访问（仅限可信环境）：**
```bash
openclaw config set gateway.controlUi.allowInsecureAuth true
openclaw gateway restart
```

---

### ❌ 问题 4：DNS 未解析

**现象：**
```
server can't find <SUBDOMAIN>: NXDOMAIN
```

**修复：**
1. 检查 Cloudflare DNS 记录：
   ```bash
   cloudflared tunnel route dns ls openclaw
   ```

2. 等待 DNS 传播（通常 1-5 分钟）

3. 清除本地 DNS 缓存：
   ```bash
   # Linux
   systemd-resolve --flush-caches
   
   # macOS
   sudo dscacheutil -flushcache
   
   # Windows
   ipconfig /flushdns
   ```

---

## 9. 验证访问

### 9.1 测试 HTTP
```bash
curl -sI http://<YOUR_SUBDOMAIN>.<YOUR_DOMAIN>
# 应返回 HTTP/1.1 200 OK
```

### 9.2 测试 HTTPS
```bash
curl -sI https://<YOUR_SUBDOMAIN>.<YOUR_DOMAIN>
# 应返回 HTTP/2 200
```

### 9.3 浏览器访问
打开浏览器访问：
```
https://<YOUR_SUBDOMAIN>.<YOUR_DOMAIN>
```

---

## 10. 后续管理

### 查看隧道状态
```bash
cloudflared tunnel info openclaw
```

### 重启隧道
```bash
systemctl restart cloudflared
```

### 查看日志
```bash
journalctl -u cloudflared -f
```

### 更新 Cloudflared
```bash
# RPM 系统
rpm -i /tmp/cloudflared.rpm

# Debian 系统
dpkg -i /tmp/cloudflared.deb
```

---

## 11. 安全建议

1. **定期更新** cloudflared 到最新版本
2. **限制访问** 在 Cloudflare 面板设置 IP 白名单（可选）
3. **启用 2FA** Cloudflare 账号开启双重验证
4. **备份凭证** 妥善保管 `~/.cloudflared/<TUNNEL_ID>.json`

---

## 12. 总结

| 配置项 | 值 |
|--------|-----|
| 访问地址 | `https://<YOUR_SUBDOMAIN>.<YOUR_DOMAIN>` |
| 协议 | HTTPS (Cloudflare 自动证书) |
| 稳定性 | 不依赖 SSH，自动重连 |
| 安全性 | Cloudflare 边缘加密 |

---

*文档生成时间: 2026-02-24*
*OpenClaw + Cloudflare Tunnel 远程访问方案*
