# luci-app-vssr (sing-box 魔改增强版)

基于原版 `jerrykuku/luci-app-vssr` 深度移植与优化，保留经典双栏卡片式 LuCI 界面，底层核心全面迁移至 **sing-box**，支持现代主流代理协议与全中文交互。

## 主要特性

- **现代协议支持（基于 sing-box）**
  - **VLESS**：支持 TCP / WS / H2 / gRPC / HTTPUpgrade / QUIC、Vision 流控、TLS 与 **REALITY**（含老版本 REALITY `ios` 指纹兼容）
  - **VMess**：支持主流传输与 TLS
  - **Hysteria2**：支持端口跳跃（`mport`）、`salamander` 混淆、`pinSHA256` 证书指纹
  - **Cloudflare WARP**：支持独立 WARP 节点、一键免费注册账号、以及**主节点链式套娃 WARP 落地出口**（全局 / 仅分流规则）
  - 兼容传统 SS / SSR / Trojan
- **智能分流与 DNS 增强**
  - 支持 **劫持 Dnsmasq 模式** 与 **监听端口模式**，支持国内 / 国外 DNS 域名分流
  - 国外 DNS 支持 **DoH (`https://`)** 与 **DoT (`tls://`)** 防污染
  - 合并 WAN IP 与域名黑白名单（直连 / 强制代理），内置最新版中国大陆 IP 与 GFW 规则列表
  - 支持单臂旁路由 `br-lan` 自动伪装与连接追踪优化
- **定时测速优选与节点检测**
  - 基本设置支持 **主服务器优先国家/地区**，防止自动切换时地区乱跳
  - 高级设置支持 **定时测速优选**（自定义周期，自动挑选优先地区内最低延时节点，带防抖动阈值）与故障切换
  - 节点列表支持 **Ping**、**TCPing** 与 **URL 测试**（端到端 `generate_204` 连通性测速）
  - 完整支持 **IPv6 节点**（订阅解析、延迟测速与防火墙规则）
- **通用架构支持**：`Architecture: all`，自动识别并安装对应架构的 `sing-box`（`x86_64` / `aarch64` / `armv7l`）

## 适用环境

- OpenWrt **21.02 / 22.03**（以及基于同版本的 iStoreOS 等，需保留 `iptables` 与 Lua 版 LuCI）
- 暂不适用于纯 `nftables` 且无 Lua LuCI 的 OpenWrt 23.05+

## 安装方法

1. 从 [Releases](../../releases) 下载最新的 `luci-app-vssr_*_all.ipk` 并上传至路由器 `/tmp/` 目录。
2. SSH 登录路由器执行安装（若缺少旧协议依赖包，可加 `--force-depends`）：
   ```sh
   opkg update
   opkg install --force-depends /tmp/luci-app-vssr_*_all.ipk
   ```
3. 安装脚本会自动下载适配当前 CPU 架构的 `sing-box` 核心（也可在 LuCI「高级设置 → sing-box 核心管理」中手动安装/更新）。

## 致谢

- 原项目：[jerrykuku/luci-app-vssr](https://github.com/jerrykuku/luci-app-vssr)
- 核心驱动：[SagerNet/sing-box](https://github.com/SagerNet/sing-box)
