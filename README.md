# Rules

适用于 Mihomo/Clash 与 Surge 的分类规则集合。

## 内容

- `clash/`：自维护分类为 classical YAML；上游分类为 `.mrs`（域名集合，IP 段另有 `*-ip.mrs`），
  以及 `private.mrs`、`cn-ip.mrs`、`private-ip.mrs`。
- `surge/`：Surge 规则列表；`china.list` 为 DOMAIN-SET 格式。
- `manifest.json`：当前规则版本及文件校验信息。

涵盖 AI、金融、美国服务、加密货币、广告、应用净化、国际站点、国内、Telegram、Google、GitHub、媒体、Apple、
Microsoft 与 Steam 等分类。`cn-ip.mrs` 用于 Mihomo/Clash 的本地 CIDR 匹配；
Surge 的国内 IP 分流使用客户端原生 `GEOIP,CN`。

上游域名与 IP 数据来自 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)（源自 v2fly domain-list-community）。
