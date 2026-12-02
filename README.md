# Windows

Windows sing-box 配置模板，配置文件为 `demo.json`。

## 内核要求

此模板面向 **reF1nd 内核**，使用了官方内核不支持的 `providers` 字段（在 `providers[0].exclude` 统一排除 `(?i)(warp)`），以及 sing-box `1.14+` 的四段式零竞速 DNS 管线（长尾匿名 `evaluate`/`respond`、`match_response: true`）与多标签规则集。

- 最低建议：**`1.14.0-beta.1-reF1nd`**。
- 推荐：最新 **`reF1nd-testing`**。
- 模板中的多标签规则集无法被旧版 `alpha.43-reF1nd` 解析。

使用官方 sing-box 内核时，请改用 [sub-store](../../tree/sub-store) 分支中的 `sfw-template.json` 和 `sfw-substore.js`。

## 网络与 TUN

- `mixed-in` 监听 `127.0.0.1:7890`。
- TUN 开启 `auto_route` 和 `strict_route`，并显式保留 `mtu: 65535` 与 `dns_mode: "hijack"`。
- `tun.platform.http_proxy` 指向本地 `127.0.0.1:7890`，供支持该平台接口的 Windows 图形客户端设置系统代理。
- TUN 省略 `udp_timeout`（使用内核默认值 `5m`）；最新内核默认已经采用 endpoint-independent UDP 映射和过滤，无需重复添加旧字段。
- `tun-in` 排在 `mixed-in` 前方仅用于统一排版；两个入站独立监听，顺序不会改变流量接管关系。
- `strict_route` 可降低 Windows 多宿主 DNS 泄漏，但可能影响 VirtualBox 等特殊虚拟网络软件。
- 如果其他代理程序已经占用 7890，需要先关闭冲突程序或自行修改 `mixed-in` 与 HTTP 代理端口。

## 私有网络与 Tailscale

- 不再写死 `192.168.1.0/24` 家庭网段，本地 LAN、回环及其他私有地址统一由 `ip_is_private` 处理。
- Tailscale 对端及已接受子网路由由 `preferred_by: "ts-ep"` 优先匹配；其余私有地址依次尝试 `bridge-out` 和 `DIRECT`。
- `bridge-out` 需要管理员权限；TUN 的 L3 流量优先走 bridge，`mixed-in` 等 L4 流量使用后续的私有地址 `DIRECT` 兜底。
- `ip_is_private` 已覆盖回环、RFC1918、链路本地、组播和未指定地址，因此不再单独保留 `127.0.0.0/8` / `::1` 规则。
- Tailscale endpoint 使用 `detour: "DIRECT"`，状态目录为 `ts-state`。
- `tailscale` 接入 MagicDNS，并开启 `accept_search_domain`，支持 `immortalwrt` 等单标签主机名。

## 进程分流

Windows 的 `process_name` 按可执行文件完整文件名精确匹配：

- IDM：`IDMan.exe`、`IEMonitor.exe` → `DOWNLOAD`。
- 网络工具：`ntrace.exe`、`iperf3.exe`、`tcping.exe`、`mtr.exe` → `DIRECT`。
- `DOWNLOAD` 包含全部订阅节点和 `DIRECT`，可在面板中手动选择下载线路。
- 每个可切换策略组仍单独保留 `interrupt_exist_connections: true`；该字段属于策略组配置，无法设置为顶层全局选项。

## DNS 与路由

- DNS 采用四段式零竞速单上游管线：Stage 0 专网与噪声短路（`tailscale`、`.local`/`.lan`、`HTTPS`/`SVCB`）→ Stage 1 已知直连例外（`[fakeip-filter, geosite-apple]`）直查 AliDNS DoH `223.5.5.5` → Stage 2 已知境外快路径（`telegram.org`、`geosite-geolocation-!cn`、`geosite-google` 走 FakeIP / Cloudflare DoH `1.1.1.1`）→ Stage 3 已知国内域（`geosite-cn`）直查 AliDNS DoH → Stage 4 仅未知长尾域名经单条匿名 `evaluate`（`2s` 超时）配合 `geoip-cn` 校验放行，未命中走 FakeIP 与 Cloudflare DoH（`final`）。
- FakeIP 启用 IPv4（`198.18.0.0/15`）与 RFC 5180 IPv6（`2001:2::/48`）地址池、反向映射（`reverse_mapping: true`）以及 `optimistic` 乐观缓存（`1h`）。
- `.local` / `.lan` 与 `HTTPS` / `SVCB` 查询直接返回空 `NOERROR`（`predefined`），减少无意义的境外查询。
- 路由按五层管线组织（Layer 0 预匹配与直连/拦截 → Layer 1 `sniff` 紧接 `protocol: "dns"` 劫持与传输守卫 → Layer 2 模式覆盖 → Layer 3 进程/业务/地区分流 → Layer 4 `resolve` + 国内兜底）；`cache.db` 保存 FakeIP，并在路由层拦截恶意/污染连接（`token.safebrowsing.apple`、`polluted-ip`）及非国内 `stun`（`stun && !geoip-cn -> reject`）。
- TUN 使用默认 DNS 劫持，代理入站由紧贴 `sniff` 之后的 `protocol: "dns"` 规则处理 `hijack-dns`。
- FakeIP 网段不再显式指定到 `PROXY`，普通连接由 `route.final: "PROXY"` 处理。
- ICMP 保持 `bypass` / `DIRECT`，并在 cn 直连规则前保留显式 `resolve`（`server: "aliyun"`、`strategy: "prefer_ipv4"`）供 `geoip-cn` 匹配。
- 继续阻止已知 DoH（`doh-block`）、污染 IP（`polluted-ip`）、非国内 STUN 与 BitTorrent 流量。
- `sniff` 之后拦截国内域名及解析出的国内 IP（`[geosite-cn, geoip-cn]`）的 UDP 443，使 QUIC 回落 TCP。
- 已取消独立 `YOUTUBE` 策略组、无引用 `HK`/`JP` 组及重复子集 `geosite-youtube`、`geosite-google-gemini`：全部 Google 服务（含 Gemini、YouTube）统一由 `geosite-google` 分流至 `US`。
- 远程规则集共 15 个（含 `geosite-meta`），集中放在 `route.rules` 后方；各来源内部按标签长度由短到长排列，Telegram DC 规则保持连续。

## 使用前填写

- `providers[0].url`：Sub-Store 或订阅下载地址。
- Tailscale `auth_key` 与 `hostname`。
- 其他按个人环境调整的 LAN 网段和端口。

## reF1nd 文档

- Provider：<https://sing-boxr.dustinwin.cc.cd/zh/configuration/provider/>
- Selector：<https://sing-boxr.dustinwin.cc.cd/zh/configuration/outbound/selector/>
- 在线文档：<https://sing-boxr.dustinwin.cc.cd/zh/configuration/>
- 更新频道：<https://t.me/sing_box_reF1nd>
