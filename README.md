# Momo-Rules

Momo（Peach iOS）全项目视频流域名代理需求分流规则，Loon 远程规则（`.list`）格式。

- 测试口径：直连 = 大陆无代理视角（出口北京阿里云，DNS 污染对照 google.com 一致）；代理 = mihomo 香港节点；测试日期 2026-11-30，148 个域名（需代理 75 / 不需代理 68 / 两者皆不可达 4 / 受环境限制未测 1）。
- 逐域名明细表（148 行）：`docs/Momo-1.77-DomainProxyMatrix.md`。

## Loon 引用

```
[Remote Rule]
https://raw.githubusercontent.com/daiyurong666/Momo-Rules/main/Momo-Direct.list, policy=DIRECT, tag=Momo-Direct, enabled=true
https://raw.githubusercontent.com/daiyurong666/Momo-Rules/main/Momo-Proxy.list, policy=PROXY, tag=Momo-Proxy, enabled=true
```

- `Momo-Proxy.list`：需代理 75 条（AV 来源站 / 黄果 / 买瓜 / 刮削 / 磁力 / 站点图鉴）。
- `Momo-Direct.list`：必须直连 9 条（115 / 迅雷 / 代理出口反被 WAF 403 的站点），需排在 Proxy 之前。
- raw 链接在大陆需经代理解析时，可改用 jsDelivr 镜像：`https://cdn.jsdelivr.net/gh/daiyurong666/Momo-Rules@main/Momo-Proxy.list`。

## 更新记录

- 2026-11-30：1.77 首版（随 javcosmos 接入与域名代理测试一并产出）。
