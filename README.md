# sub-store

Sub-Store 动态生成 sing-box 配置模板。

## 目录说明

- `template/`：存放远程模板文件。
- `js/`：存放 Sub-Store 脚本操作文件。

## 文件说明

- `template/sfi-template.json`：sing-box for iOS 模板。
- `js/sfi-substore.js`：配套 iOS 模板的 Sub-Store 脚本操作。
- `template/sfw-template.json`：sing-box for Windows 模板，保留 Windows 原配置结构，但移除官方内核不支持的 `providers` 动态订阅字段。
- `js/sfw-substore.js`：配套 Windows 模板的 Sub-Store 脚本操作，用订阅节点动态填入 `PROXY`、`GLOBAL`、`HK`、`TW`、`SG`、`US`、`JP`、`EMBY`、`SPEEDTEST` 等分组。

## Windows 用法

远程文件填写：

```text
https://raw.githubusercontent.com/fa1nes/singbox-configs/sub-store/template/sfw-template.json#noCache
```

脚本操作填写，链接已默认追加关闭缓存参数：

```text
https://raw.githubusercontent.com/fa1nes/singbox-configs/sub-store/js/sfw-substore.js#type=0&name=你的订阅名称#noCache
```

如果使用组合订阅：

```text
https://raw.githubusercontent.com/fa1nes/singbox-configs/sub-store/js/sfw-substore.js#type=1&name=你的组合订阅名称#noCache
```

## iOS 用法

远程文件填写：

```text
https://raw.githubusercontent.com/fa1nes/singbox-configs/sub-store/template/sfi-template.json#noCache
```

脚本操作填写，链接已默认追加关闭缓存参数：

```text
https://raw.githubusercontent.com/fa1nes/singbox-configs/sub-store/js/sfi-substore.js#type=0&name=你的订阅名称#noCache
```

如果使用组合订阅：

```text
https://raw.githubusercontent.com/fa1nes/singbox-configs/sub-store/js/sfi-substore.js#type=1&name=你的组合订阅名称#noCache
```

## 参数说明

- `type=0` 表示单条订阅。
- `type=1` 表示组合订阅。
- `name` 是 Sub-Store 中订阅或组合订阅的名称，不是显示名称。
- `landing_name` / `landing_type` 可选，指向落地订阅（`landing_type` 与 `type` 同义）。带上
  这两个参数才会生成链式节点，例如
  `...sfw-substore.js#type=0&name=入口订阅&landing_name=落地订阅&landing_type=0#noCache`。
- `#noCache` 表示关闭 Sub-Store 拉取远程文件/脚本时的缓存，模板链接和脚本链接都已默认携带。
- 生成后的 Windows 配置不依赖 sing-box `providers` 字段，可用于官方 sing-box 内核。

## 链式代理

配置了 `landing_name` 之后，脚本会把入口订阅里命中的节点和落地订阅里的节点配成一条链，
链节点形如 `Taizhou->HK` / `IEPL->HK`，其 `detour` 指向入口节点；入口节点本身不再出现
在策略组里，只在 `detour` 引用中保留。

- 入口的判定看节点名：包含 `IEPL`、`IPLC`、`Tencent`、`Taizhou`、`Shanghai`（含缩写
  `SHA`）或 `Beijing` 即视为入口。大小写不敏感，`TencentCloud-HK`、`SHA-CU-JP` 这类写法也认，
  中文 `腾讯云` / `台州` / `上海` / `北京` 会先归一成 ASCII 再匹配。
- 配对分两种：入口**自带地区**（`IEPL-HK`、`Tencent-SG`）只与该地区落地配对；入口**不带
  地区**（`Taizhou`、`Shanghai`、`Beijing`）与每个地区各配一条，于是每个地区组里都能选到
  「从台州出去」还是「从上海出去」。
- 落地地区限定为 `HK`、`TW`、`SG`、`US`、`JP`、`DE`。落地订阅里没有对应地区节点时，该入口
  不做链式处理、保持直连，也不会产生悬空引用；认不出地区的落地节点直接丢弃。
- 落地订阅里的节点只用于配对，不会作为独立节点出现在面板上。

## 地区组与分流升级

- 已取消独立 `YOUTUBE` 策略组与重复子集 `geosite-youtube`、`geosite-google-gemini`（模板远程规则集精简为 14 个）：全部 Google 服务（含 Gemini、YouTube）统一由 `geosite-google` 分流，模板中默认指向 `PROXY`，脚本检测到订阅存在 `US` 节点并创建 `US` 组时自动升级为 `US`，无 `US` 节点时保持回落 `PROXY`。
- 脚本仍按订阅中的香港节点动态创建 `HK` 策略组并支持 `HK` 落地链式节点配对（`IEPL->HK` 等），但不再为 Gemini 单独分流至 `HK`。
