---
name: vultr-hy2-verge
description: 用户要按之前的流程用 Vultr 搭梯子、重建新加坡 Hysteria 2、从 Windows 用 Xshell 管理 Ubuntu、导出独立 Clash Verge 本地配置或排查节点速度时使用。默认中文逐步指导，用户自己操作。
---

# Vultr 新加坡个人节点

## 协作方式

只给步骤和命令，不接管电脑、登录服务器或代付。根据最新截图从未完成的环节继续。每轮只给当前任务、执行位置、成功标志和失败分支。用户要完整教程时才一次列出全部步骤。区分已安装、已监听、已放行、已导入、实际出口已验证。保留原有订阅和 SSH 管理入口。不要索取密码、私钥、付款码、完整 YAML 或带凭据的截图。旧截图出现过的密码不得复用到新部署。

## 1 选购或复用

先确认有没有可复用的实例。新建时指导用户进入 Vultr 的 Compute → Instances → Create Instance。优先新加坡 Shared CPU，Ubuntu 24.04 LTS x64，1 vCPU、1 GB、公共 IPv4、数量 1。曾用 vhp-1c-1gb，25 GB NVMe、2 TB、每月 6 美元仅作历史参考。当场核对地区、流量池、超额费用和总价。按需取消付费备份并提醒需自行保管恢复材料，默认不加 VPC、付费 DDoS 或启动脚本。付款、开机、重装和销毁由用户决定。Pending 时等待，Running 且分配 IPv4 后继续，勿重复创建。

## 2 Windows 登录

Xshell 新建 SSH 会话，主机填实例 IPv4，端口 22。使用实例详情显示的用户名和对应密钥或初始密码。示例假定 root，普通用户先确认 sudo 权限并进入 sudo -i。首次连接从 Vultr 实例右上角显示器图标进入网页控制台，独立核对同一算法的指纹。Windows scp 与 Xshell 可能请求不同算法。

```bash
for k in /etc/ssh/ssh_host_*_key.pub; do ssh-keygen -lf "$k"; done
```

不匹配就停止。超时则重连。粘贴出现 ^[[200~ 或多余 ~ 时按 Ctrl+C，手输短命令。以下检查在 Xshell 远端执行。

```bash
cloud-init status --wait
uname -m
free -h
ufw status verbose
ss -tulnp
systemctl is-active hysteria-server
```

确认初始化完成，识别 UDP 443 占用者。已有节点只需导出时跳到第 5 步。已配置的服务器不要重跑初始化。首次安装前服务不存在属正常。

## 3 全新实例安装

官方说明 https://v2.hysteria.network/docs/getting-started/Server-Installation-Script/ 。先核对当前安装器。逐条执行，失败即停。下载后可用 less 查看，按 q 退出。

```bash
apt-get update && apt-get install -y curl openssl ca-certificates
curl -fsSL https://get.hy2.sh/ -o /root/install-hy2.sh
less /root/install-hy2.sh
bash /root/install-hy2.sh
hysteria version
systemctl show hysteria-server -p User -p Group
```

确认 hysteria 用户和组存在，配置路径为 /etc/hysteria/config.yaml。下面仅用于安装器刚创建的示例。先备份，私钥归 root、服务组可读。证书采用当前公网 IP，换 IP 后需更新证书和客户端。到期前续签并重新导出。

## 4 写入配置并启动

将 PUBLIC_IPV4 替换成实例公网 IPv4。代码块在远端 Bash 整段执行。密码仅写入文件。

```bash
(
set -eu
umask 077
cd /etc/hysteria
ip='PUBLIC_IPV4'
test "$ip" != PUBLIC_IPV4
test ! -e server.key && test ! -e server.crt || exit 1
test ! -e config.yaml.original
cp -p config.yaml config.yaml.original
openssl req -x509 -nodes -newkey rsa:2048 -days 365 -keyout server.key -out server.crt -subj "/CN=$ip" -addext "subjectAltName=IP:$ip"
pass=$(openssl rand -hex 24)
test "${#pass}" = 48
tmp=$(mktemp ./config.XXXXXX)
cat > "$tmp" <<EOF
listen: :443
tls:
  cert: /etc/hysteria/server.crt
  key: /etc/hysteria/server.key
auth:
  type: password
  password: "$pass"
EOF
chown root:hysteria server.key server.crt "$tmp"
chmod 640 server.key server.crt "$tmp"
mv "$tmp" config.yaml
systemctl enable --now hysteria-server
)
```

保持 SSH 窗口开启。UFW 已启用时先确认实际 SSH 端口已允许，再执行 ufw allow 443/udp。若 Vultr 绑定防火墙组，同步允许 UDP 443 并保留 SSH。不要清空防火墙。未启用 UFW 时先规划管理规则，勿直接启用导致失联。

```bash
systemctl is-active hysteria-server
systemctl is-enabled hysteria-server
ss -ulnp | grep ':443 '
```

预期 active、enabled、hysteria 占用 UDP 443。失败时查看 journalctl -u hysteria-server -n 30 --no-pager，先脱敏再分享错误。检查权限、路径、缩进、端口冲突。勿用全员可读权限解决私钥问题。

## 5 导出独立配置

只适配上述单密码格式。用服务端实际值，不依赖之前会话变量。生成 Halcyon.yaml，已有同名文件则停止。使用支持 Hysteria2 指纹校验的 Mihomo 内核。参考 https://wiki.metacubex.one/config/proxies/hysteria2/ 。不要关闭证书验证来绕过错误。

```bash
(
set -eu
umask 077
cd /etc/hysteria
out=/root/Halcyon.yaml
test ! -e "$out" || { echo '目标已存在，请另取文件名'; exit 1; }
ip=$(openssl x509 -in server.crt -noout -ext subjectAltName | sed -n 's/^ *IP Address:\([0-9.]*\) *$/\1/p')
test -n "$ip"
openssl x509 -in server.crt -checkend 0 -noout
pass=$(awk -F'"' '/^  password:/ {print $2}' config.yaml)
fp=$(openssl x509 -in server.crt -noout -fingerprint -sha256 | cut -d= -f2 | tr -d ':')
[[ "$pass" =~ ^[0-9a-fA-F]{48}$ ]] || { echo '检查认证格式'; exit 1; }
[[ "$fp" =~ ^[0-9a-fA-F]{64}$ ]] || exit 1
set -C
cat > "$out" <<EOF
mixed-port: 7890
allow-lan: false
mode: rule
ipv6: false
proxies:
  - name: SG-01-Singapore
    type: hysteria2
    server: "$ip"
    port: 443
    password: "$pass"
    sni: "$ip"
    fingerprint: "$fp"
    skip-cert-verify: false
    alpn: [h3]
proxy-groups:
  - name: 新加坡节点
    type: select
    proxies: [SG-01-Singapore, DIRECT]
rules:
  - IP-CIDR,$ip/32,DIRECT,no-resolve
  - IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - DOMAIN-SUFFIX,cn,DIRECT
  - GEOIP,CN,DIRECT
  - MATCH,新加坡节点
EOF
ls -l "$out"
)
```

## 6 下载与验收

Windows PowerShell 本地执行。先确认下载目录没有同名文件，若有则另取本地名。输入 SSH 密码时无回显。

```powershell
$ip = Read-Host 'VPS 公网 IPv4'
$file = "$env:USERPROFILE\Downloads\Halcyon.yaml"
if (Test-Path -LiteralPath $file) { throw '已有同名文件' }
scp "root@${ip}:/root/Halcyon.yaml" "$file"
if ($LASTEXITCODE -eq 0) { explorer.exe /select,"$file" }
```

在 Clash Verge 的订阅页拖入本地文件，独立启用。保留硅谷订阅，不合并、不覆盖。选规则模式、系统代理、关闭 TUN 和局域网访问。选新加坡节点，确认代理组没有选 DIRECT。测试延迟，再看连接日志核对国内直连、国外代理和实际出口 IP。若失败，切回旧订阅，核对服务状态、防火墙、客户端版本、密码和证书指纹。配置文件含凭据，避免上传或公开分享。泄露时建议更新服务端密码、重启并重新导出，旧配置随之失效。

## 7 测速诊断

先在家庭宽带关闭系统代理和 TUN 测附近同运营商节点，换另一个测速点复核。再固定测速服务器、网络和时间段，比较直连和新加坡代理，每组测三次取中位数。换热点时一次只改接入网络，注意流量消耗。结束恢复规则模式。记录出口、上下行 Mbps、空闲与负载延迟。Windows 本地用 ping -n 30 和 tracert -d 加 VPS 地址。中间超时不等于丢包，ICMP 不代表 UDP 质量。高延迟不能单独证明绕行某国。上传偏低时先查后台上传、有线对照和 VPS 负载，不凭单次测速升级套餐。备用 WireGuard 另行配置并验证，不能把计划写成已完成。

