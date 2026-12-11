# YuKiFiaVSSR

<p align="center">


<img width="512" height="512" alt="happy" src="https://github.com/user-attachments/assets/f3e163b4-3719-4e44-baa1-7e0cc21ce20b" />





  
  <b>基于经典 Luci-app-VSSR 深度现代化重构的 OpenWrt 科学上网插件</b><br>
</p>

---

## 项目简介

**YuKiFiaVSSR** 是在原版 `jerrykuku/luci-app-vssr` 基础上进行的现代化移植与性能增强分支。  
它保留了原版广受好评的 **双栏卡片式节点界面与国旗图标交互**，并将原本老旧的 V2Ray / Xray / 原生 Hysteria 内核全部统一迁移至轻量高效的 **sing-box** 引擎，同时补充了现代协议、DoH/DoT 防污染分流、Cloudflare WARP 链式落地、定时最低延时优选、Ping/TCPing/URL 三合一测速以及 IPv6 节点支持。

---

## 核心特性总览

### 1. 现代协议与高性能内核（sing-box 驱动）
全面使用 **sing-box**（建议 `1.11+`，推荐 `1.14+`）替代高内存占用的旧版核心，CPU 与内存开销显著降低：
- **VLESS**
  - 支持传输协议：`TCP`、`WebSocket (WS)`、`HTTP/2 (H2)`、`gRPC`、`HTTPUpgrade`、`QUIC`
  - 支持流控：`xtls-rprx-vision`
  - 支持加密与伪装：`TLS`、**REALITY**（内置对老版本 REALITY 服务端的 `ios` uTLS 指纹兼容开关）
- **VMess**
  - 支持 `TCP`、`WS`、`H2`、`gRPC`、`HTTPUpgrade`、`QUIC` 及 `TLS`
- **Hysteria2**
  - 原生支持 `sing-box` Hysteria2 出站
  - 支持多端口跳跃（`server_ports` / `mport` 区间，如 `35000-39000`）
  - 支持 `salamander` 混淆密码、`pinSHA256` 证书公钥指纹校验与上下行速率配置
- **Cloudflare WARP（WireGuard）**
  - **独立 WARP 节点**：可直接作为代理节点使用
  - **一键免费注册**：在节点编辑页点击一键注册，即可自动生成 Cloudflare WARP 私钥、公钥、对端地址、IPv4/IPv6 内网地址与 `reserved` 字段
  - **WARP 链式套娃落地出口**：在基本设置中可将主节点流量通过 WARP 二次封装出站，解决机场节点共享 IP 导致的 ChatGPT / Claude / Netflix / Disney+ 弹盾或锁区问题；支持选择 **全局所有代理流量** 或 **仅分流规则与强制代理域名** 走 WARP 落地
- **传统协议兼容**：完整保留 `Trojan`、`Shadowsocks (SS)`、`ShadowsocksR (SSR)` 与本地 `Socks5 / HTTP` 代理入站

---

### 2. 智能 DNS 解析与防污染分流
针对国内外混合访问场景重构了 DNS 架构：
- **两种运行模式**：
  1. **劫持 Dnsmasq 模式（推荐）**：通过 `sing-box` 内置 DNS 分流引擎接管解析，国内域名直连国内 DNS，海外域名走防污染隧道 DNS，兼顾国内 CDN 调度速度与海外无污染解析。
  2. **监听端口模式**：在指定本地端口（默认 `5335`）提供 DNS 服务，方便搭配外部 DNS 组件。
- **支持加密上游 DNS**：
  - 国外 DNS 原生支持 **DoH**（`https://1.1.1.1/dns-query`、`https://8.8.8.8/dns-query` 等）、**DoT**（`tls://1.1.1.1:853`、`tls://dns.quad9.net:853` 等）及传统 UDP DNS
  - 国内 DNS 支持阿里 DNS、腾讯 DNSPod、114DNS 及其 DoT/DoH 加密模式
- **自定义国内外 DNS 域名分流列表**：可直接填写指定域名后缀强制走国内 DNS 或强制走国外防污染 DNS

---

### 3. 极简合并式访问控制与规则数据库
- **白名单与直连 IP 合并**：将 WAN 白名单 IP/CIDR 与白名单域名整合，直连域名与国内 APP 零干扰直出
- **强制代理 IP 与域名合并**：将强走代理的 WAN IP/CIDR（如 Telegram 网段 `149.154.160.0/20` 等）与强制代理域名整合，TCP/UDP 统一接管
- **内置最新规则库**：预置更新版中国大陆 IP 段（`china_ssr.txt`）与 GFW 域名列表（`gfw_list.conf`），支持一键在线刷新
- **流媒体与 AI 分流**：开启 `sing-box 路由分流` 后，可分别为 YouTube、Netflix、Disney+、Prime Video、TVB、台湾视频及自定义规则指定独立节点

---

### 4. 定时测速优选与防地区乱跳
- **基本设置 — 主服务器优先国家/地区**：
  - 可预设优先地区（香港 HK、台湾 TW、日本 JP、新加坡 SG、美国 US、韩国 KR、英国 GB、德国 DE）或输入自定义地区关键词，也可设为“不限地区”
- **高级设置 — 两种自动切换策略**：
  1. **定时测速优选（推荐）**：按自定义周期（如 `600` 秒）自动对已启用自动切换的节点测速，优先在目标国家/地区中挑选延时最低的节点使用
  2. **仅故障切换**：仅当当前主节点不可用时自动切换至优先地区内最低延时备用节点
- **防抖动保护机制**：仅当候选节点比当前节点快 **15ms 以上**、当前节点不可达或当前节点不在优先地区时才触发切换，避免节点延迟微弱波动导致频繁断流重连；若优先地区全部节点均不可用，则自动回退至其他可用节点保证不断网

---

### 5. 节点测速三合一 & IPv6 节点全支持
- **三种节点测速模式**：
  - **Ping 测试**：ICMP 真实往返延迟测试（自动适配 IPv4 `ping` 与 IPv6 `ping6`）
  - **TCPing 测试**：TCP 握手建连耗时测试（毫秒级精度）
  - **URL 测试**：控制并发数（防止低配路由器内存溢出），为待测节点临时拉起本地 socks5 通道访问 `http://www.gstatic.com/generate_204`，测量真实端到端可用性与延迟
  - 支持点击单个节点卡片上的延迟徽章按当前模式单独重测
- **IPv6 节点全链路兼容**：
  - 订阅解析支持 `[IPv6]:port` 格式（VLESS / Hysteria2 / Trojan）
  - `sing-box` 配置生成自动规范化 IPv6 地址格式
  - 防火墙规则自动跳过 IPv4 `iptables` 对 IPv6 服务器地址的无效插入，支持 `resolveip -6` 解析纯 IPv6 域名
- **订阅与导入增强**：
  - 订阅下载优先使用 `curl`（支持自动跟随跳转、超时重试）并保留 `wget-ssl` 回退，修复暂停服务后 `dnsmasq` 重启间隙拉取失败的问题
  - 自动识别 Base64 编码订阅与纯文本多行链接订阅
  - 支持单条节点链接一键导入（VLESS / VMess / Hysteria2 / Trojan / SS / SSR）
- **多源在线 GeoIP 归属地识别**：移除体积庞大的离线 `.mmdb` 库，改为结合节点备注关键词与在线多源 IP 归属地查询（带本地缓存），准确展示出口 IP、国家代码与国旗图标

---

### 6. 网络与单臂旁路由优化
- 启用时自动调整内核网络参数（`nf_conntrack_tcp_be_liberal=1`、`nf_conntrack_max=65536`、`tcp_fastopen=3`、`tcp_mtu_probing=1`、TCP 缓冲区调优等）
- 自动识别单臂旁路由（默认出口为 `br-lan`）并补充 `MASQUERADE` 规则，解决旁路由场景下的回程丢包与访问异常
- 全插件统一中文化（菜单、基本设置、节点编辑、访问控制、订阅、高级设置及运行日志）

---

## 适用系统与硬件架构

| 项目 | 说明 |
| :--- | :--- |
| **适用固件** | **OpenWrt 21.02 / 22.03** 及同内核分支（如 iStoreOS 22.03 等，需基于 `iptables` 与 Lua 版 LuCI） |
| **不适用固件** | 纯 `nftables` 且移除 Lua LuCI 的 OpenWrt 23.05+ / 24.10+ |
| **支持架构** | `x86_64`（软路由）、`aarch64`（如斐讯 N1、NanoPi R2S/R4S/R5S 等）、`armv7l`（硬路由） |
| **安装包类型** | `Architecture: all`（单包通用，自动识别 CPU 架构并拉取对应 `sing-box`） |

---

## 安装与升级指南

### 全新安装
1. 前往 [Releases](../../releases) 页面下载 `YuKiFiaVSSR-1.0.0-Beta_all.ipk`。
2. 将 `.ipk` 上传至路由器 `/tmp/` 目录，SSH 登录路由器后执行：
   ```sh
   opkg update
   opkg install --force-depends /tmp/YuKiFiaVSSR-1.0.0-Beta_all.ipk
   ```
   > **提示**：由于包内仍兼容部分旧协议入口，若你的软件源缺少 `pdnsd-alt`、`xray-plugin` 等旧包，加上 `--force-depends` 即可正常安装。
3. 安装脚本会自动检测路由器架构并下载安装对应版本的 `sing-box` 核心。若安装时路由器暂未联网，也可在安装后前往 **LuCI → 服务 → YuKiFiaVSSR → 高级设置 → sing-box 核心管理** 点击一键安装。

### 从旧版 `luci-app-vssr` 升级
本包已在控制文件中声明 `Conflicts: luci-app-vssr` 与 `Replaces: luci-app-vssr`。为避免旧文件残留并保留现有配置，建议先卸载旧包再安装新包（`/etc/config/vssr` 会被自动保留）：
```sh
opkg remove luci-app-vssr
opkg install --force-depends /tmp/YuKiFiaVSSR-1.0.0-Beta_all.ipk
rm -rf /tmp/luci-indexcache /tmp/luci-modulecache
```
安装完成后刷新浏览器即可在 LuCI **「服务」** 菜单下看到 **YuKiFiaVSSR**。

---

## 常见问题（FAQ）

1. **为什么订阅更新时选择“不使用代理更新”偶尔会报错？**  
   因为暂停服务时会重启 `dnsmasq`。`1.0.0-Beta` 已加入重启等待与 `curl` 自动重试机制；如果机场域名在国内直连本身被阻断，请将订阅设置中的更新方式改为通过代理更新。
2. **为什么选了优选地区后节点没有立刻切走？**  
   为了防止网络微弱抖动造成频繁断流，只有在当前节点不可达、不在目标地区，或新节点比当前节点延时低 **15ms 以上** 时才会切换。
3. **如何获得最佳性能？**  
   在 **基本设置 → 多线程并发数** 中保持默认 `自动 (按 CPU 核心数)`，DNS 保持 **劫持 Dnsmasq 模式** 并将国外 DNS 设为 DoH/DoT（如 `https://1.1.1.1/dns-query`）。

---

## 致谢

- 原作者项目：[jerrykuku/luci-app-vssr](https://github.com/jerrykuku/luci-app-vssr)
- 核心引擎：[SagerNet/sing-box](https://github.com/SagerNet/sing-box)
- 欢迎提交 Issue 与 Pull Request 一起完善 **YuKiFiaVSSR**！
