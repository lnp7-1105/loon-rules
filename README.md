# loon-rules

Loon 规则订阅：`Direct.list`（直连）、`Proxy.list`（代理）、`Static.list`（静态代理策略）、`ApplePush`（Apple 推送直连）。

## 补充规则文件（需在 Loon 里按说明挂接）

- `TikTokSupplement.list`：TikTok 的 5 个 byteimg 精确主机（`p1-tt` / `p26-tt` / `p3-tt-ipv6` 等），与 TikTok 订阅同策略。放在 **Direct.list 之前**，其余 `byteimg.com` 子域仍由 Direct.list 直连。
- `OfficeLoginProxy.list`：`login.microsoftonline.com`、`login.live.com`，走 Proxy。放在 Direct.list 之前，只覆盖两个登录主机，不动 `microsoftonline.com` / `live.com` 整个后缀。

## 不在仓库里的本地配置（需在 Loon 配置里手动改）

```text
# [Rule] 的 FINAL 前加入，拒绝 QUIC，避免 UDP/443 在代理不支持时回退直连：
PROTOCOL,QUIC,REJECT
```

```text
# [General] 单独设置，让代理不支持的 UDP 流量失败关闭（应用一般会回退 TCP）：
udp-fallback-mode = REJECT
# 如还要求禁用所有经 Loon 处理的 UDP/443，再加（也会影响直连 HTTP/3）：
disable-udp-ports = 443
```

```text
# CN REGION 的 GEOIP 行规范为：
GEOIP,CN
# 不加 no-resolve：加了会让域名目标不解析、破坏按 IP 回落匹配。仅当只想匹配字面 IP 时才加。
```

```text
# [Rule] 本地精确例外（按需，只加需要的行）：
# Crashlytics 必须代理时：Proxy.list 的原行会被 Apple 订阅先命中，加这条才真正接管（或从 Apple 订阅副本排除该后缀）。
DOMAIN-SUFFIX,crashlytics.com,自动选择
# dns.google 必须走自动选择时：
DOMAIN-SUFFIX,dns.google,自动选择
# GitHub 头像应随 GitHub 代理时（aliyuncs.com 根域继续直连）：
DOMAIN-SUFFIX,github-avatars.oss-cn-hongkong.aliyuncs.com,自动选择
# 两个香港测速主机应走代理时：
DOMAIN,speedtest.hk.chinamobile.com,自动选择
DOMAIN,speedtestbb.hk.chinamobile.com,自动选择
```

- `dns.google` 走自动选择时，在 Loon 的 DNS 页面单独核对加密 DNS 出站及是否允许回落到普通 DNS。
- `run.app` 不要整条提到本地 `[Rule]`，会抢走 AI 订阅的窄规则 `AND,((DOMAIN-KEYWORD,antigravity-auto-updater-),(DOMAIN-SUFFIX,run.app))`；其他 Cloud Run 服务按需加各自的精确 `DOMAIN` 规则。
- DNS 防泄漏无法只凭规则列表确认：检查实际配置的 `hijack-dns`、DNS 服务器及其出站路径。
- ChatGPT Voice：域名部分 AI 订阅已有 `chatgpt.livekit.cloud`、`host.livekit.cloud`、`turn.livekit.cloud`。单独待补的是官方动态 IP 表中、实际以 IP 为目标的 UDP 3478 流量，需要专门分流时按官方表生成 `AND,((PROTOCOL,UDP),(DEST-PORT,3478),(IP-CIDR,<前缀>,no-resolve))` 绑定 AI 策略，IPv6 前缀用 `IP-CIDR6`。不要单独按端口代理，会把其他应用的 UDP 3478 一并接管。官方表：https://openai.com/chatgpt-voice.json（数百个 /32 前缀且会变，按需现生成，不要硬编码进仓库）。

## 例外（刻意保留，勿“修复”）

- `emby.381617.xyz` / `embyt.381617.xyz` 在 Direct.list 中直连，而 `381617.xyz` 其余子域在 Proxy.list 中走代理。这是刻意的分流例外。
- `google.cn` / `gstatic.cn` / `googleapis.cn` 虽与后置 Google 订阅重复，刻意放国内服务直连段，保留；只想切其中一个后缀时只改那一条。
- `stripe.com` / `stripecdn.com` 与后置 CN Domain 的 `DOMAIN-KEYWORD,stripe` 重叠；`myip.la`、`lightlayer.cn`、`appcenter.ms`、`nyti.ms`、`clarity.ms`、`wnluo.com` 也被后置 CN Domain 覆盖。当前是前置显式策略先接管，全部保留，尤其不要因 `.cn` 或 `.ms` 后缀把现有代理例外当作重复项删掉。
- Proxy.list 的 `eu.org` 先于 Speedtest Intl 匹配 `fla.brisanet.eu.org`、`speed.brisanet.eu.org`、`speedtest.edsaed.eu.org`，截图中两组策略相同，仅需在将来策略分开时做精确例外。

## 2026-12-10 清理说明

按订阅顺序去重，依据公开镜像快照（IamNewHands/loon-rules，`2e41066`；Kelee 源在审计环境返回 403，以 Loon 实际下载内容复核为准）逐项核对后删除：

- Direct.list：`bytedance.com` / `bytedance.net` 保留直连（复审改回）；**保留 `byteimg.com`**——TikTok.lsr 只含 5 个 `p*-tt.byteimg.com` 精确主机，未覆盖整个后缀，见 `TikTokSupplement.list`。
- Static.list：删 `paypalobjects.com`（PayPal.lsr）、TikTok 四项（TikTok.lsr）、AI 六项（AI.lsr）；`tiktokminis.us` 保留原处（复审改回）；`oaiusercontent.com` 不重复加，AI.lsr 已含。
- Proxy.list：删 GitHub 5 项、Google 9 项；**保留 8 项兜底**：`dns.google`、`googlevideo.com`、`adtrafficquality.google`（前置靠 `DOMAIN-KEYWORD,google` 覆盖）、`recaptcha.net`、`app-analytics-services.com`、`run.app`、`crashlytics.com`、`speedtest.net`。
- ApplePush：`push.apple.com` 保留，`akadns.net` 收窄为 `push-apple.com.akadns.net` + `courier-push-apple.com.akadns.net`，`apple.com.edgekey.net` 关键词改为两个后缀。

## 2026-12-10 复审修正（Sol）

上轮有 4 处误删 / 过度收窄，本轮已改回，原因都以镜像 `2e41066` 实测为准：

- **Direct.list**：`bytedance.com` / `bytedance.net` 恢复直连。两个共享根域也是抖音等国内业务的，TikTok 订阅本身也含它们，整条删或整体提前订阅都会误伤。TikTok 只接管 5 个 byteimg 精确主机，见 `TikTokSupplement.list`。
- **Static.list**：`tiktokminis.us` 恢复原处。现有证据只证明该域下有 Minis 内容实例，不能认定它是 TikTok 登录 / 主视频流 / 推送必需端点；只有明确要 Minis 跟随 TikTok 出口时才移动。
- **Proxy.list**：`recaptcha.net`、`app-analytics-services.com`、`run.app`、`crashlytics.com`、`speedtest.net` 恢复为代理兜底。上轮把“当前被覆盖”等同于“可以撤掉自建兜底”是错的：前置 Google 靠 `DOMAIN-KEYWORD,google` 覆盖 `dns.google` 等三项（不是没有覆盖），一旦失效，后置 CN Domain 含 `recaptcha.net`、`app-analytics-services.com` 的直连规则，会误送直连。`speedtest.net` 与 Speedtest Intl 策略相同，留作测速兜底。最终删除只剩 GitHub 5 项、Google 9 项。
- **ApplePush**：`push.apple.com` 恢复（独立保障推送，不依赖后置 Direct）；补 `courier-push-apple.com.akadns.net`（`push-apple.com.akadns.net` 覆盖不到它）；`DOMAIN-KEYWORD,apple.com.edgekey.net` 改为两个可核对边界的后缀。另注意 Apple.lsr:1475 也有 `DOMAIN-SUFFIX,akadns.net`，只改这里收不住，Apple 订阅的自建副本也要同步移除该宽后缀。
- **`sora.com` 删除不变**：OpenAI 已停止 Sora 网页、App 和 API，数据导出入口 `sora.chatgpt.com/sunset` 由 `chatgpt.com` 覆盖，自建 AI 副本也无需继续把它当核心业务后缀。
- **其余复核无漏报**：原仓库 9 条 `IP-CIDR`／`IP-CIDR6` 全部带参数，仓库里没有 `GEOIP` 或 `IP-ASN`；镜像中唯一没带参数的 IP 类规则仍是 `REGION_SPLITTER:1` 的 `GEOIP, cn`，Kelee 实际订阅版本仍待核对。
