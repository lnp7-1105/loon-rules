# loon-rules

Loon 规则订阅：`Direct.list`（直连）、`Proxy.list`（代理）、`Static.list`（静态代理策略）、`ApplePush`（Apple 推送直连）。

## 补充规则文件（需在 Loon 里按说明挂接）

- `TikTokSupplement.list`：`tiktokminis.us`，与 TikTok 订阅同策略。放在 TikTok 订阅之后、Static.list 之前。
- `OfficeLoginProxy.list`：`login.microsoftonline.com`、`login.live.com`，走 Proxy。放在 Direct.list 之前，只覆盖两个登录主机，不动 `microsoftonline.com` / `live.com` 整个后缀。

## 不在仓库里的本地配置（需在 Loon 配置里手动改）

```text
# [Rule] 的 FINAL 前加入，拒绝 QUIC，避免 UDP/443 在代理不支持时回退直连：
PROTOCOL,QUIC,REJECT
```

```text
# [General] 单独设置，让代理不支持的 UDP 流量失败关闭（应用一般会回退 TCP）：
udp-fallback-mode = REJECT
```

```text
# CN REGION 的 GEOIP 行规范为：
GEOIP,CN
# 不加 no-resolve：加了会让域名目标不解析、破坏按 IP 回落匹配。仅当只想匹配字面 IP 时才加。
```

- DNS 防泄漏无法只凭规则列表确认：检查实际配置的 `hijack-dns`、DNS 服务器及其出站路径。
- ChatGPT Voice：语音走 UDP 3478，服务器 IP 段由官方动态 JSON 维护，不要手工硬编码过期 IP；可依赖 TCP 443 回退。

## 例外（刻意保留，勿“修复”）

- `emby.381617.xyz` / `embyt.381617.xyz` 在 Direct.list 中直连，而 `381617.xyz` 其余子域在 Proxy.list 中走代理。这是刻意的分流例外。

## 2026-12-10 清理说明

按订阅顺序去重，依据公开镜像快照（IamNewHands/loon-rules，Kelee 源在审计环境返回 403，以 Loon 实际下载内容复核为准）逐项核对后删除：

- Direct.list：删 `bytedance.com` / `bytedance.net`（TikTok.lsr 已覆盖）；**保留 `byteimg.com`**——TikTok.lsr 只含个别 `p*-tt.byteimg.com` 主机，未覆盖整个后缀。
- Static.list：删 `paypalobjects.com`（PayPal.lsr）、TikTok 四项（TikTok.lsr）、AI 六项（AI.lsr）；`tiktokminis.us` 移至 `TikTokSupplement.list`；`oaiusercontent.com` 不重复加，AI.lsr 已含。
- Proxy.list：删 GitHub 5 项、Google 13 项、`speedtest.net`（SpeedtestInternational.lsr）；**保留 `dns.google`、`googlevideo.com`、`adtrafficquality.google`**——Google.lsr 未含这三项，Proxy 是唯一覆盖。
- ApplePush：删 `push.apple.com`（Direct.list 的 `apple.com` 已覆盖），`akadns.net` 收窄为 `push-apple.com.akadns.net`。
