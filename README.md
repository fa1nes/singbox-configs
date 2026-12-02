# Linux / OpenWrt / ImmortalWrt

Linux 网关与 OpenWrt / ImmortalWrt 透明代理模板，配置文件为 `demo.json`。

## 内核要求

模板使用 reF1nd 的 `providers` 扩展以及 sing-box `1.14+` 的多标签规则集、四段式零竞速 DNS 管线、Tailscale、API 服务和 TUN DNS 模式。

- 最低建议：**`1.15.0-alpha.14-reF1nd`**（开启 `route_exclude_address_set: ["geoip-cn"]` 时，需要 `v1.15.0-alpha.14` 合入的 `31731968f` 修复才能保证直发国内 IP 53 端口的明文 DNS 先被 `hijack-dns` 接管）。
- 推荐：最新 **`reF1nd-testing`**。
- 旧版 `alpha.43-reF1nd` 无法解析数组形式的 `route.rule_set[].tag`。

## TUN 与透明代理

- TUN 开启 `auto_route`、`auto_redirect` 和 `strict_route`，显式保留 `mtu: 65535` 与 `dns_mode: "hijack"`，并启用 `route_exclude_address_set: ["geoip-cn"]` 将国内流量在首包即交还内核原生转发。
- `auto_redirect` 使用 nftables，并可自动接入 OpenWrt fw4。
- 仅接管 `br-lan`，接口名称不同的设备需要自行修改 `include_interface`。
- TUN 省略 `udp_timeout`（使用内核默认值 `5m`）；最新内核默认已经使用 endpoint-independent UDP NAT，无需旧的 `endpoint_independent_nat` 字段。
- Linux 本机地址的 DNS 无法完全依赖 TUN DNAT，因此保留了回环地址 53 端口的显式 `hijack-dns` 规则。

## 私有网络

- `inbound: "ts-ep"` 且 `ip_is_private` 的流量直接走 `DIRECT`，排在 `bridge-out` 之前（OpenWrt fw4 默认拦截 `bridge0` 转发）。
- TUN 等 L3 流量优先由 `bridge-out` 直接转发私有地址。
- `socks-lan` 等 L4 流量由 bridge 后方的 `ip_is_private -> DIRECT` 规则兜底，避免私有地址落入代理。
- `ip_is_private` 已覆盖回环、RFC1918、链路本地、组播和未指定地址，因此删除单独的回环 DIRECT 规则，并将通用私有地址规则放到 IPv6 防护之前。
- 不再写死 `192.168.1.0/24` 家庭网段；Tailscale 优先匹配后，其余私有地址统一交给 bridge / DIRECT。
- 网络诊断工具直连（`DIRECT`），ICMP 使用内核级 `bypass` / `DIRECT`；在路由末端 cn 规则前保留显式 `resolve`（`server: "aliyun"`、`strategy: "prefer_ipv4"`）供 `geoip-cn` 匹配。
- 每个可切换策略组仍单独保留 `interrupt_exist_connections: true`，该字段没有顶层全局写法。

网络工具进程：

```text
nexttrace
ntrace
iperf3
tcping
mtr
mtr-packet
```

## Tailscale

- Tailscale endpoint 使用 `detour: "DIRECT"` 和 `ts-state` 状态目录。
- `tailscale` 接入 MagicDNS，并开启 `accept_search_domain` 支持单标签主机名。
- `preferred_by: "ts-ep"` 自动匹配 MagicDNS、Tailscale 对端及已接受路由。
- 模板默认广播 `192.168.1.0/24`，并声明为出口节点；不需要时应删除 `advertise_routes` 或 `advertise_exit_node`。

## LAN SOCKS 与控制面板

- SOCKS5：`0.0.0.0:7891`，必须替换模板用户名和密码；如不使用可删除该入站。
- sing-box 官方 API：`0.0.0.0:9090`，提供官方 Dashboard。
- Clash API：`0.0.0.0:9091`，提供 Zashboard。
- 两个 API 都监听 LAN，必须替换示例密钥，并通过防火墙限制可信网段访问。

## DNS、缓存与规则

- DNS 采用四段式零竞速单上游管线：Stage 0 专网与噪声短路（`tailscale`、`.local`/`.lan`、`HTTPS`/`SVCB`）→ Stage 1 已知直连例外（`[fakeip-filter, geosite-apple]`）直查 AliDNS DoH `223.5.5.5` → Stage 2 已知境外快路径（`telegram.org`、`geosite-geolocation-!cn`、`geosite-google` 走 FakeIP / Cloudflare DoH `1.1.1.1`）→ Stage 3 已知国内域（`geosite-cn`）直查 AliDNS DoH → Stage 4 仅未知长尾域名经单条匿名 `evaluate`（`2s` 超时）配合 `geoip-cn` 校验放行，未命中走 FakeIP 与 Cloudflare DoH（`final`）。
- FakeIP 启用 IPv4（`198.18.0.0/15`）与 RFC 5180 IPv6（`2001:2::/48`）地址池、反向映射（`reverse_mapping: true`）以及 `optimistic` 乐观缓存（`1h`）。
- `.local` / `.lan` 与 `HTTPS` / `SVCB` 查询直接返回空 `NOERROR`（`predefined`），减少无意义的境外查询与隐私泄漏。
- `cache.db` 持久化 FakeIP，并在五层路由管线（Layer 0 预匹配与直连/拦截 → Layer 1 `sniff` 紧接 `protocol: "dns"` 劫持与传输守卫 → Layer 2 模式覆盖 → Layer 3 业务/地区分流 → Layer 4 `resolve` + 国内兜底）中拦截恶意/污染连接（`token.safebrowsing.apple`、`polluted-ip`）及非国内 `stun`（`stun && !geoip-cn -> reject`）。
- 保留 TUN 默认 DNS 劫持、回环 DNS 劫持和 `protocol: "dns"` 处理。
- FakeIP 网段不再显式指定到 `PROXY`，普通连接由 `route.final: "PROXY"` 处理。
- 继续阻止已知 DoH（`doh-block`）、DoT（`tcp/853`）与污染 IP（`polluted-ip`）。
- 已取消独立 `YOUTUBE` 策略组、无引用 `HK`/`JP` 组及重复子集 `geosite-youtube`、`geosite-google-gemini`：全部 Google 服务（含 Gemini、YouTube）统一由 `geosite-google` 分流至 `US`。
- 远程规则集共 11 个，集中放在 `route.rules` 后方通过 jsDelivr 下载；各来源内部按标签长度排序。
- Provider 在 `providers[0].exclude` 统一排除 `(?i)(warp)`，并通过独立的 `sub-download` HTTP 客户端直连更新；规则集与面板资源通过 `rule-download` 获取（`services[api].dashboard` 省略默认 `download_url`，保留 `http_client: "rule-download"`）。

## 使用前填写

- Provider 订阅地址。
- Tailscale 密钥、主机名与实际广播网段。
- SOCKS 用户名、密码。
- 9090/9091 API 密钥。
- `br-lan`、LAN 网段及持久化目录等设备相关值。

## reF1nd 文档

- Provider：<https://sing-boxr.dustinwin.cc.cd/zh/configuration/provider/>
- Selector：<https://sing-boxr.dustinwin.cc.cd/zh/configuration/outbound/selector/>
- 在线文档：<https://sing-boxr.dustinwin.cc.cd/zh/configuration/>
- 更新频道：<https://t.me/sing_box_reF1nd>
