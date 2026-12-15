---
layout: post
title: "不用 Cloudflare 也能加速：香港边缘节点 + SSH 隧道回源"
date: 2026-12-15 10:00:00 +0800
categories: [infra, network]
tags: [vps, cloudflare, ssh-tunnel, caddy, latency]
---

## 一、国内访问慢，时间花在哪儿了？

从上海打开我的站点，偶尔要等好一会儿才有响应。走 Cloudflare（CF）时，慢的时候光是连上边缘、完成 TLS 握手就要 1.0–1.5s。

同一个测点，TLS 耗时在 0.31–1.48s 之间波动，中位数是 1.013s。等到首字节返回（TTFB），中位数是 1.186s。

后来我把 HTTPS 入口换到香港，上海测到的 TTFB 从 1.19s 降到 0.18s。源站还在上海。

## 二、为什么我没继续调 CF 配置

我遇到的瓶颈在两段线路上。国内连 CF 边缘时，TLS 握手耗时不稳。遇到动态请求，境外边缘还得回上海取数据。

提高缓存命中率能省掉部分回源，但新连接仍要完成 TLS 握手。像 `/api` 这样每次都要回源的请求，两段都省不了。

问题不在 CDN 本身。继续调缓存收益有限，我决定换个入口，分开测建连和回源。

## 三、香港终止 TLS，SSH 隧道回上海

我在香港用 Caddy 终止 TLS，再把请求交给本机的 SSH 转发端口。

```text
用户 → 香港 VPS 203.0.113.10:443（Caddy，Let's Encrypt）
        └→ reverse_proxy 127.0.0.1:18080
             └→ SSH 隧道 -L 127.0.0.1:18080:127.0.0.1:18080
                  └→ ubuntu@<源站公网IP>:18080（源站 nginx，不对外开放）
```

香港侧的 18080 只监听回环地址；源站 nginx 监听的是 `0.0.0.0:18080`，靠安全组不放行来挡住公网访问。更稳的做法是把它改成只监听 `127.0.0.1`，双保险。香港机器仍需能通过 SSH 登录源站。

## 四、为什么不开源站 443 直连

这个站点面向全球用户，也带一点个人试验的性质——备案不在这个阶段的计划里。

国内云对未备案域名的 80/443 有使用限制。所以我不把源站直接暴露在公网，而是把 HTTPS 入口放在香港，源站留在国内，两者用隧道连接。早期用 Cloudflare 也是同一个思路：入口在境外，源站在境内。

## 五、具体配置

先让上海的 nginx 监听 `18080`。建议只绑 `127.0.0.1:18080`（而不是 `0.0.0.0`），配合安全组双保险。下面的域名、源站公网 IP 和公钥需要替换成自己的值。

### 香港 VPS 上的 Caddyfile

```caddyfile
demo.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:18080 {
        header_up Host {http.request.host}
        header_up X-Real-IP {http.request.remote.host}
        header_up X-Forwarded-For {http.request.remote.host}
        header_up X-Forwarded-Proto {http.request.scheme}
    }
}
```

### 香港 VPS 上的 SSH 隧道

这是 systemd 服务单元里 `[Service]` 下的启动命令。

```ini
ExecStart=/usr/bin/ssh -F /dev/null -N -T -i /etc/edge/tunnel_key \
  -L 127.0.0.1:18080:127.0.0.1:18080 \
  -o BatchMode=yes -o IdentitiesOnly=yes -o ExitOnForwardFailure=yes \
  -o ServerAliveInterval=30 -o ServerAliveCountMax=3 \
  ubuntu@<源站公网IP>
```

`-L` 左边的回环地址指香港机器，右边的指上海源站。

### 上海源站的 authorized_keys

将隧道公钥连同前面的选项写入 `ubuntu` 用户的 `~/.ssh/authorized_keys`，保持一行。

```text
restrict,port-forwarding,permitopen="127.0.0.1:18080" ssh-ed25519 AAAA...
```

`permitopen` 把本地转发的目标限定到源站 nginx。

## 六、实测对比

| 测点 | 路径 | TLS 中位数 | TTFB 中位数 |
|---|---|---|---|
| 上海 | Cloudflare 边缘 | 1.013s | 1.186s |
| 上海 | 香港边缘 | 0.072s | 0.177s |
| 台湾 | Cloudflare 边缘 | 0.371s | 0.789s |
| 台湾 | 香港边缘 | 0.069s | 0.198s |

CF 那两组数字测的是 Cloudflare 边缘（`cloudflare.com`，同一张网）——因为域名已切到香港、无法再走 CF；切换前记录的 1.0–1.6s 与本次复测吻合。香港那两组用 `--resolve` 强制指向香港 IP。各测点重复请求，分别取中位数。

```bash
domain='demo.com'
curl -sS -o /dev/null --resolve "$domain:443:203.0.113.10" \
  -w 'tls=%{time_appconnect} ttfb=%{time_starttransfer}\n' "https://$domain/"
```

表里的 TLS 是从请求开始到 TLS 握手完成的累计时间，包含 TCP 建连。TTFB 也是从请求开始计时，两列不能相加。

上海这组 TLS 抖动从 0.31–1.48s 收窄到 0.07–0.10s。香港经隧道回上海的 TTFB 约 76–105ms。跨境回源还在，省下的时间主要在握手完成之前。

## 七、踩过的五个坑

### TLS 循环跳转

**现象**　浏览器一直跳转到同一个 HTTPS 地址。

**原因**　CF 用 Flexible 模式通过 HTTP 连 Caddy，Caddy 又强制跳回 HTTPS。

**解决**　切换期间如果还走 CF，就在 Caddy 证书生效后改用 Full (strict)。正式切换后，域名直接指向香港 VPS。

### 隧道断了，/media 和 /api 一起挂

**现象**　HTTPS 握手正常，媒体和接口请求却都失败了。

**原因**　它们共用同一条隧道。Caddy 能接入请求，不代表请求能到 nginx。

**解决**　用 `ExitOnForwardFailure=yes` 让 SSH 在绑定端口失败时退出，配合保活和 systemd 自动重启。它检测不到远端 nginx 故障，还得监控实际请求。

### SSH 连得上，端口却转不通

**现象**　SSH 认证成功，访问香港的转发端口时却被拒绝。

**原因**　公钥上只写了 `restrict` 和 `permitopen`。后者只限定目标，没把转发权限打开。

**解决**　在两者之间显式加上 `port-forwarding`，重新建立隧道。

### 视频能播，拖动进度条却卡住

**现象**　视频从头播放正常，拖到中间就一直等。

**原因**　浏览器发了 Range 请求，服务端却返回整个文件。

**解决**　用有效的单段 Range 分别测试源站和香港入口，确认两边都返回 `206 Partial Content`，并核对 `Content-Range`。

### 源站日志里全是香港机器的 IP

**现象**　不同访客在业务日志里看起来都来自香港机器。

**原因**　应用拿到的是代理地址。走 SSH 本地转发时，nginx 直接看到的连接对端其实是源站本机的回环地址。

**解决**　让 Caddy 用实际访客地址覆盖 `X-Forwarded-For`。源站只在隧道专用的监听入口信任来自 `127.0.0.1` 的这个头，别直接采信访客传来的值。

## 八、每月 ¥74，值不值？

CF 免费，香港 VPS 约 ¥74/月。上海测到的 TTFB 中位数，原来是现在的约 6.7 倍。对我来说，光是握手耗时稳定下来，就值得多维护一条隧道。

## 九、附录：我用的香港 VPS

我自己在用 DigitalVirt 香港 Plus C1-1C1G（1 核 / 1GB / 10G NVMe / 200Mbps），目前跑得挺稳定。

- 月付原价 ¥87/月，优惠码 `idcoffer`，折后 ¥73.95/月。
- 年付优惠码 `DigitalVirt/Annually/20FF`。

我用的就是这家：[DigitalVirt](https://digitalvirt.com/aff.php?aff=1568)

### 说明

文中 `demo.com`、`203.0.113.10` 均为占位，实际使用时替换成自己的域名和 VPS 公网 IP；`AAAA...` 是公钥示意，端口 `18080` 可按需修改。
