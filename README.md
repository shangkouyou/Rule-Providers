# Rule-Providers

个人使用的 **Mihomo / Clash Meta** 域名规则集仓库。

所有规则文件位于 [`Mihomo/`](./Mihomo) 目录，可通过 `raw.githubusercontent.com` 直接引用。

## 目录结构

```
Rule-Providers/
├── README.md
├── ICO/
│   └── favicon.ico
└── Mihomo/
    ├── 21Proxy.list
    ├── 21US.list
    ├── 21LAN.list
    ├── UK-WI-FICalling.list
    ├── Disney.list
    ├── Stripe.list
    ├── Apple-PrivateRelay.list
    └── ...（ACL4SSR 快照）
```

## 文件说明

| 文件 | 规则数 | 说明 | 来源 |
|---|---:|---|---|
| `21LAN.list` | 154 | 强制直连白名单（银行 / 支付 / 政务 / 国内常用） | 自维护 |
| `21Proxy.list` | 142 | 独立出口分组（交易所 / AI / 流媒体 / Meta 等） | 自维护 |
| `21US.list` | 4 | 需美洲/欧洲出口（按出口 IP 地区封锁，台湾等出口会 403） | 自维护 |
| `Disney.list` | 4 | 迪士尼 / Disney+（地区封锁，须排在 ProxyMedia 之前） | 自维护 |
| `Stripe.list` | 12 | Stripe 支付平台 / Link（须排在 OpenAi / ProxyMedia / 21Proxy 之前，统一走 21Proxy） | 自维护 |
| `Apple-PrivateRelay.list` | 19 | Apple 隐私代理 / OHTTP / Gateway / 地图定位 / Siri & PCC / Apple News（须排在 ProxyMedia / Apple 之前） | 自维护 |
| `Apple.list` | 29 |  | ACL4SSR 快照 |
| `Bahamut.list` | 5 |  | ACL4SSR 快照 |
| `BanAD.list` | 588 |  | ACL4SSR 快照 |
| `BanProgramAD.list` | 1016 |  | ACL4SSR 快照 |
| `Bilibili.list` | 20 |  | ACL4SSR 快照 |
| `BilibiliHMT.list` | 21 |  | ACL4SSR 快照 |
| `Bing.list` | 3 |  | ACL4SSR 快照 |
| `ChinaCompanyIp.list` | 208 |  | ACL4SSR 快照 |
| `ChinaDomain.list` | 635 |  | ACL4SSR 快照 |
| `ChinaMedia.list` | 38 |  | ACL4SSR 快照 |
| `Download.list` | 22 |  | ACL4SSR 快照 |
| `Epic.list` | 6 |  | ACL4SSR 快照 |
| `GoogleCN.list` | 29 |  | ACL4SSR 快照 |
| `GoogleFCM.list` | 44 |  | ACL4SSR 快照 |
| `LSProxy.list` | 2 |  | ACL4SSR 快照 |
| `LocalAreaNetwork.list` | 37 |  | ACL4SSR 快照 |
| `Microsoft.list` | 79 |  | ACL4SSR 快照 |
| `NetEaseMusic.list` | 37 |  | ACL4SSR 快照 |
| `Netflix.list` | 40 |  | ACL4SSR 快照 |
| `Nintendo.list` | 15 |  | ACL4SSR 快照 |
| `OneDrive.list` | 17 |  | ACL4SSR 快照 |
| `OpenAi.list` | 17 |  | ACL4SSR 快照 |
| `Origin.list` | 7 |  | ACL4SSR 快照 |
| `ProxyGFWlist.list` | 6986 |  | ACL4SSR 快照 |
| `ProxyMedia.list` | 372 |  | ACL4SSR 快照 |
| `Sony.list` | 5 |  | ACL4SSR 快照 |
| `Steam.list` | 18 |  | ACL4SSR 快照 |
| `SteamCN.list` | 16 |  | ACL4SSR 快照 |
| `Telegram.list` | 13 |  | ACL4SSR 快照 |
| `UK-WI-FICalling.list` | 12 | 英国 EE WiFi Calling（ePDG） | 自维护 |
| `UnBan.list` | 31 |  | ACL4SSR 快照 |
| `YouTube.list` | 14 |  | ACL4SSR 快照 |

## 在 Mihomo 中引用

```yaml
rule-providers:
  21US:
    type: http
    behavior: classical
    format: text
    url: "https://raw.githubusercontent.com/shangkouyou/Rule-Providers/main/Mihomo/21US.list"
    path: ./ruleset/21US.list
    interval: 86400
  21Proxy:
    type: http
    behavior: classical
    format: text
    url: "https://raw.githubusercontent.com/shangkouyou/Rule-Providers/main/Mihomo/21Proxy.list"
    path: ./ruleset/21Proxy.list
    interval: 86400
  21LAN:
    type: http
    behavior: classical
    format: text
    url: "https://raw.githubusercontent.com/shangkouyou/Rule-Providers/main/Mihomo/21LAN.list"
    path: ./ruleset/21LAN.list
    interval: 86400
  Disney:
    type: http
    behavior: classical
    format: text
    url: "https://raw.githubusercontent.com/shangkouyou/Rule-Providers/main/Mihomo/Disney.list"
    path: ./ruleset/Disney.list
    interval: 86400
  Stripe:
    type: http
    behavior: classical
    format: text
    url: "https://raw.githubusercontent.com/shangkouyou/Rule-Providers/main/Mihomo/Stripe.list"
    path: ./ruleset/Stripe.list
    interval: 86400
```

### rules 中的顺序（重要）

`21US` 必须排在 `21Proxy` **之前**，否则会被 `21Proxy` 抢先命中，仍然走 21Proxy 的默认出口：

```yaml
rules:
  # ...
  - RULE-SET,21US,美国节点        # 放最前，指定美国/欧洲出口
  - RULE-SET,21Proxy,21Proxy     # 其余走 21Proxy 策略组
  # ...
```

同理，`Disney` 必须排在 `ProxyMedia` **之前**。`ProxyMedia.list`（ACL4SSR 快照）里也有一份 disney / bamgrid / dssott 规则，不前置就会被它抢先命中：

```yaml
rules:
  # ...
  - RULE-SET,ChinaMedia,国内媒体
  - RULE-SET,Disney,国外媒体       # 必须先于 ProxyMedia
  - RULE-SET,ProxyMedia,国外媒体
  # ...
```

同理，`Stripe` 必须排在 `OpenAi` / `ProxyMedia` / `21Proxy` **之前**。`OpenAi.list` 与 `ProxyMedia.list` 里都有 `DOMAIN-SUFFIX,stripe.com`，不前置就会被它们抢走（支付页 / 风控走美国节点、静态资源直连）；另外 `21Proxy.list` 原有的 `DOMAIN-KEYWORD,hbo` 会误匹配 `dashboard.stripe.com`（dashboard 含子串 hbo），现已改为 `DOMAIN-KEYWORD,hbo.`。

```yaml
rules:
  # ...
  - RULE-SET,UnBan,全球直连
  - RULE-SET,Stripe,21Proxy        # Stripe 全家统一走 21Proxy，必须在 OpenAi 之前
  - RULE-SET,21Proxy,21Proxy
  - RULE-SET,OpenAi,OpenAi
  - RULE-SET,ProxyMedia,国外媒体
  # ...
```

## 图标

`ICO/favicon.ico` 为 Mihomo 面板中策略组使用的图标：

```yaml
icon: "https://raw.githubusercontent.com/shangkouyou/Rule-Providers/main/ICO/favicon.ico"
```

## 维护约定

- **注释必须独立成行。** Mihomo 的 `format: text` 解析器只跳过以 `#` 开头的整行，
  不会剥离行尾注释；`DOMAIN-SUFFIX,x.com  # 说明` 会把注释当成域名的一部分，导致该条规则**静默失效**。
- 本仓库所有文件均为 **classical** 文本格式，引用时 `behavior` 请设为 `classical`。
- 支持的写法：`DOMAIN`、`DOMAIN-SUFFIX`、`DOMAIN-KEYWORD`、`IP-CIDR`、`IP-CIDR6` 等。
- `IP-CIDR` / `IP-CIDR6` 规则建议带 `no-resolve`。
- ACL4SSR 相关文件为某一时点的快照，**不会随上游自动更新**；需要刷新时重新拉取覆盖即可。

## 变更记录

- **2026-12-20**
  - `21Proxy.list` 新增 **Pickle**（pickle.com，AI 智能体 / 私人 AI Agent）相关规则（127 → 142 条）：
    - 自有域：`pickle.com`（一条覆盖 www / app / cdn / downloads / builder / shop / open / open-alpha / open-dev）、`pickle.ai`（301 → pickle.com，同一 Vercel 部署）、`picklemem.com`（后端域，覆盖 `character-api-prod` / `character-avatars-prod` / `character-observability-prod` / `character-operator-prod`、`<kr|jp|sg|hk|tr>-prod.browser-session.picklemem.com` 等全部子域）。
    - 官方 App 依赖（取自 `https://pickle.com/api/backend-endpoints` 的 `environment_document` prod 配置）：`d3h202kifjtcwm.cloudfront.net`（素材 / 媒体 CDN）、`d1w82wb16pm6sy.cloudfront.net`（downloads.pickle.com 实际 CNAME）、`df8ww7ecrf78h.cloudfront.net`（cdn.pickle.com 实际 CNAME）、`pickle-u5w3ao7e.livekit.cloud`（LiveKit 实时语音）、`stt-rt.soniox.com`（Soniox 实时语音转写）、`kernel.sh` / `onkernel.com`（Kernel 云端浏览器执行环境）。
    - 开发 / 预览环境：`pickle-ai.vercel.app`、`*-pickle-ai.vercel.app`（前端 JS 判定的同项目预览域）、`interactive-character-five.vercel.app`（dev）、`interactive-character-alpha.vercel.app`（alpha）。
    - 截图中的 `xdx-pickle.labi.de5.net` 实测是第三方「Pickle 邀请链接接力」社区页（非官方），只放行该主机，不放行整个 `de5.net`。
    - 域名来源：`pickle.com` 首页 JS、`/api/backend-endpoints` 环境文档、Certspotter 证书 CT（pickle.com 11 个 / picklemem.com 655 个名称）、DNS 实测。

- **2026-12-15**
  - 新增 **`Stripe.list`**：Stripe 支付平台独立规则集（12 条），含 `stripe.com` / `stripecdn.com` / `stripe.network` / `stripe.net` / `stripe.dev` / `stripe.events` / `stripe.global` / `stripeassets.com` / `stripeusercontent.com` / `stripe-terminal-local-reader.net` / `link.com`（Link by Stripe）及 Terminal 用 S3 单域。
  - 解决 Stripe 分流散落问题：`OpenAi.list`（第 18 行）和 `ProxyMedia.list`（第 375 行）均含 `DOMAIN-SUFFIX,stripe.com`，`b.stripecdn.com` / `m.stripe.network` 无规则落 MATCH，`dashboard.stripe.com` 又被 `DOMAIN-KEYWORD,hbo` 误命中 21Proxy；现在全部由 `Stripe.list` 在规则最前统一接管，走 21Proxy 策略组（与交易所同一出口）。
  - `21Proxy.list`：`DOMAIN-KEYWORD,hbo` → `DOMAIN-KEYWORD,hbo.`（只匹配 HBO 域本身，不再误配 dashboard / 其他含 hbo 子串的域名；HBO Max / HBO Now / HBO GO 另有独立 keyword）。规则数仍为 127。
  - **排序要求**：`RULE-SET,Stripe` 必须放在 `RULE-SET,OpenAi`、`RULE-SET,ProxyMedia`、`RULE-SET,21Proxy` 之前。

- **2026-12-14**
  - 新增 **`Disney.list`**：迪士尼 / Disney+ 独立规则集（4 条），从 `21Proxy.list` 里拆出来单独维护。
  - `DOMAIN-KEYWORD,disney` 覆盖 `disneyplus.com` / `disney.com` / `disney.go.com` / `disney-plus.net` / `disneystreaming.com` 及全部子域；`bamgrid.com`（鉴权 / API）和 `dssott.com`（视频流 CDN）域名里不含 disney，必须单列；另含 `hotstar.com`（Disney+ Hotstar，印度 / 东南亚，用不到可删）。
  - 实测：直连 `https://www.disneyplus.com/` 会 302 到 `/welcome/unavailable`（`Sorry, Disney+ is not available in your region.`），台湾出口返回完整首页约 2.4 MB；`global.edge.bamgrid.com/token` 直连 403、代理 401。**地区封锁必须走代理**，但台港新日美都有落地，所以不做 `21US` 那种地区限定。
  - **排序要求**：`RULE-SET,Disney` 必须放在 `RULE-SET,ProxyMedia` 之前。`ProxyMedia.list`（ACL4SSR 快照）里也有一份 disney / bamgrid / dssott 规则，不前置会被它抢走。
  - `21Proxy.list` 维持 127 条不变（本次没有往里加东西）。

- **2026-12-07**
  - `21Proxy.list` 新增 Today AI（`today.ai`）：一条 `DOMAIN-SUFFIX` 覆盖主站、`auth` / `api` / `assets` 子域以及全部 Vercel 预览域；实测台港新日美欧六个出口与直连均可通，**无地区封锁**，故留在 `21Proxy.list` 而非 `21US.list`。
  - `21Proxy.list` 新增 `posthog.com`（Today AI 唯一的站外依赖，也覆盖其他站点的 PostHog 分析 SDK）。

- **2026-11-23**
  - 新增 `21US.list`：放**按出口 IP 地区放行、只认美洲/欧洲**的域名。
  - `21Proxy.list` 移除 Logicc 相关 4 条（`logicc.com`、`clerk.com`、`dookapi.com`、`tlt-cdn.com`），迁入 `21US.list`。

- **2026-10-25**
  - 新建仓库，规则文件统一归入 `Mihomo/` 目录。
  - 新增 `ICO/favicon.ico` 图标。
  - `21Proxy.list` 新增 OKX / 欧易（OE）域名：`okx.com`、`okex.com`、`oklink.com`、`okx.cab`。
  - `21LAN.list` 修正 53 条带行尾注释的规则（原写法在 Mihomo 中不生效）。
  - 去除重复规则（`DOMAIN-KEYWORD,lovart`）。
