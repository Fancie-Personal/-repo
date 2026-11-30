# MyClash-Local

基于 [AIsouler/MyClash](https://github.com/AIsouler/MyClash)，保留个人分流定制。

## 本次同步

- 合并日期：2026-11-30。
- 上游提交：[`80c5747`](https://github.com/AIsouler/MyClash/commit/80c5747608f2f1a55c5d98009a54606eeb091f81)。
- 上游原始快照：`upstream/mihomoScript.js`，下次合并可作为三方合并基线。
- 跟进 GitHub 和家宽节点组、极简模式自动选择、节点与 hosts 匹配优化、群晖直连，以及域名规则优先于服务 IP 兜底。
- 规则与图标 CDN 跟进上游切换到 Fastly；Emby 改用 bett-rules，移除旧 emos 规则。Fake-IP 使用 `cn` 集合并保留本地例外；QUIC 使用上游新的 `cn` / `cn_ip` 判断，保留本地默认开启。链式代理功能跟进恢复，默认关闭。
- Bettbox 开关名称跟进上游：`极简国内外分流模式`、`生成高低倍率组`、`屏蔽代理QUIC流量`。使用自定义开关的设备在同步后应核对这些设置。
- 保留 Telegram 进程代理、Minecraft/Xbox/原神直连、Steam 商店代理与游戏直连、国内 DoH、全部订阅 hosts 和国内分流兜底。

## DNS 出口设计

| 用途 | 解析器与出站 |
| --- | --- |
| 默认业务查询 | Cloudflare / Google 的 IP DoH，显式 `#默认代理` |
| 国内规则集、特定游戏域名及直连解析 | AliDNS / DNSPod 的 IP DoH，显式 `#DIRECT` |
| DoH 引导解析、普通节点解析 | 同上，直连 IP DoH，不混用 system、UDP 53 或 DoT |
| 机场私有节点解析 | 保留订阅的节点专用策略；复制进业务 DNS 时收窄为实际节点精确域名 |

使用 IP DoH 可避免解析国外 DoH 主机名所需的额外引导查询。默认国外池不设直连 fallback，代理失效时不会自动改用国内解析。`respect-rules: false` 是有意设置：解析器已用 `#` 显式指定出站，不再按解析器 IP 二次选路。TLS 证书校验保持开启，DoH 不优先使用 HTTP/3。

机场私有 DNS 可能仍需明文协议，这是节点接入的兼容例外，不应用于普通网站。国内/指定直连业务和节点解析按设计仍会使用直连解析器，不能把此方案称为“全部 DNS 经代理”。

TUN 保持 `strict-route: true`，并劫持 UDP/TCP 53。Windows 严格路由用于限制多宿主 DNS 绕过；Bettbox 的后续覆写、应用自己的 DoH/DoT、绕过 TUN 的应用或其他加速器仍可能改变实际行为。系统代理模式也不等于所有应用的 DNS 都被接管。

## 使用与核验

Kryptex 矿池域名 `kryptex.network`（含香港、美国等地区节点）以及 `SRBMiner-MULTI.exe` 进程优先直连。矿池域名排除 Fake-IP，并使用直连国内 DoH 解析；Kryptex 网站和账号域名不受这条域名例外影响。同步脚本并重新应用订阅后，已有矿池连接需重新连接，才能验证新规则。

在 Bettbox 同步 `MyClash-Local` 后重新应用订阅；关闭 DNS 覆写，避免向 nameserver 追加系统 DNS。原有 TUN 访问控制按游戏/加速器需求保留。

同步地址：`https://cdn.jsdelivr.net/gh/Fancie-Personal/-repo@main/bettbox/MyClash-Local.js`。CDN 有缓存时可用 GitHub Raw，或将 `main` 换成所需提交 SHA。

验证须查看最终生效配置，并在应用后做 DNS 泄漏测试或抓包。代码检查不能证明当前运行环境绝无泄漏；测试国内直连域名时看到国内解析器属于上述设计。

## 验证记录

运行 `node bettbox/tests/check.cjs`：23 项定制检查，包括宽泛机场 DNS 策略隔离、游戏分流、GitHub 和家宽分组、QUIC 开关、极简模式及关闭 Telegram 分组后的引用完整性。

另使用该上游提交的测试套件验证：188 项通过（含原版精简脚本的 90 项），包含 ES2026 检查和真实 QuickJS 运行。上游一项 hosts 测试的两条断言按本分支“保留全部订阅 hosts”的既定行为调整，未改变其他测试预期。

历史发布中的模拟订阅配置曾通过官方 Mihomo v1.19.32 的 `-t` 校验。此前发布中核验过该内核发布包的 SHA-256，以及两处国外 IP DoH 经 Bettbox、两处国内 IP DoH 直连的 HTTPS 连通性。这些结果不代替应用更新后的全机泄漏测试。

## 参考

- [wchiway/mihomo-proxy](https://github.com/wchiway/mihomo-proxy)：参考分层 DNS 和显式代理 DoH 的思路，未直接套用其 system DNS 或关闭严格路由设置。
- [LanternCX/mihomo-rules](https://github.com/LanternCX/mihomo-rules)：对照加密节点解析和 Windows TUN 接管设置，未引入其整套规则或 fallback。
- [Mihomo DNS 官方文档](https://wiki.metacubex.one/config/dns/)：DNS 各层用途、显式指定代理、引导解析。
- [Mihomo TUN 官方文档](https://wiki.metacubex.one/config/inbound/tun/)：DNS 劫持与 Windows strict-route 的能力边界。

保留上游 MIT 版权；原始快照版权归 AIsouler/MyClash 作者所有。

## 微信原生上传兼容（2026-11-13）

微信主进程及 `WeChatHelper`、`WeChatAppEx` 以进程名优先直连，并保留整个微信应用包的路径规则（支持系统和用户 Applications 目录）。脚本将 `find-process-mode` 设为 `always`，为没有域名的 IP 连接提供进程匹配；微信规则先于 QUIC 拦截和海外兜底。客户端后续覆写若设为 `off`，进程规则仍会失效，应核对最终生效配置。

现有微信域名直连、国内加密 DNS 和 Fake-IP 排除保留。更改不会让其他进程的全部流量直连；强制进程识别可能增加少量查询开销。同步、重新应用后，由用户重发失败图片验证，不将脚本校验通过等同于实际上传恢复。回退时撤销本次微信进程兼容提交并重新同步，保留之后无关提交。

## 2026-11-13 上游增量合并

- 探测超时从 3000 调整为 5000 ms；600 秒间隔与 lazy 仅下发给自动选择、负载均衡组。地区手动组排列在对应自动组之前。
- 引入上游 `priorityRules`：个人进程/域名和局域网例外 → 广告规则 → 通用国内分流 → QUIC 与服务域名 → 国内/私网 IP → 服务 IP → 原有 GEO 兜底。微信、游戏、挖矿等个人例外继续优先。
- 国内/私网 IP 规则移到服务 IP 规则之前，减少国内 CDN 被服务 IP 集合带去代理。
- 保留国内加密 DNS 及显式 `#DIRECT`；不引入上游的 system 或明文抖音解析。保留微信进程 `always`、Fake-IP 例外、订阅 hosts、节点 DNS 隔离及原有兜底。
- 上游原始快照同步更新；配置检查与业务实测是不同的验证阶段。

## 2026-11-16 上游增量合并

- 当订阅没有提供节点解析器，或其值为 null、空数组、空白字符串时，也按订阅 hosts 改写节点 server，避免已有入口映射被忽略。显式私有节点 DNS 继续保留原先行为。
- 节点解析器统一处理数组和单个字符串，过滤空项，保留原来的 listen/loopback 改写条件。
- 保留全部订阅 hosts、精确节点 DNS 隔离、微信进程/媒体直连、国内加密 DNS、TUN/IPv6 及所有个人分流，不更改客户端运行状态。
- 新增三项针对空解析器、单个私有解析器和 loopback 字符串的回归检查。
- 本次验证：20 项定制检查、适配既有 hosts 设计后的 188 项上游/ES2026/QuickJS 检查通过。模拟配置使用本地合成规则集通过原生 Mihomo `-t`，验证语法与引用，不代表远程规则内容或真实网络请求已验证。当前真实订阅的新旧输出在节点、组、默认选择、规则、DNS、hosts、TUN、IPv6 和微信进程识别方面完全一致。未更新/重连任何设备或验证微信实际图片上传。

## 2026-11-17 上游增量合并

- 跟进上游缩小 Emby 分流范围：保留 `RULE-SET,emby,Emby` 和原有 Emby 策略组，移除两个独立域名例外 `mb3admin.com`、`nubebelle.com` 以及宽泛的 `DOMAIN-KEYWORD,emby`。不在 Emby 规则集内的相关域名将继续匹配后续规则或代理兜底，不再仅因域名含 emby 就强制进入 Emby 组。
- 仅移除上游自带的三条 Emby 规则；个人微信、挖矿、游戏、Telegram 规则、节点与策略组、加密 DNS、hosts、TUN/IPv6 和代理兜底保留。
- 更新上游快照，并增加 Emby 策略范围及关闭分组后的引用完整性检查。
- 本次验证：21 项定制检查、适配既有 hosts 行为后的 188 项上游/ES2026/QuickJS 检查通过；原生 Mihomo `-t` 使用本地合成规则集校验通过。真实当前订阅新旧输出仅少上述三条 Emby 规则，节点、策略组成员/默认选择、DNS、hosts、TUN、IPv6、微信进程识别及其他规则顺序均一致。未同步设备或验证真实 Emby/微信业务。

## 2026-11-27 上游增量合并

- 已有目的 IP 命中私网规则集时，在通用域名规则前直连，且无需额外解析。个人例外及广告规则仍优先，保留后续私网 IP 和 GEO 兜底。
- 增加国内游戏下载域名规则集，直连并使用现有国内 IP DoH。其余规则集、分流选择和 DNS 出站保持原样。
- 保留 `MATCH` 作为最后一条规则和原有 QUIC 策略。上游附在 `MATCH` 后的 UDP 拒绝规则不会被匹配，因此本分支省略该行。
- 本次验证：22 项定制检查通过。原版及适配本分支的上游套件各通过 188 项，包含 ES2026 和 QuickJS。适配范围仅为完整覆写脚本的两条订阅 hosts 断言，原版精简脚本的预期保持原样。
- Mihomo v1.19.33 使用测试节点、两个真实规则集（私网 IP 和国内游戏下载）及本地合成的其余规则集，通过 `-t`。当前订阅以完整及极简模式对比生成结果，差异仅为两条规则、一个规则提供者及对应的国内 DoH 策略。客户端实际加载和微信业务未做实测。

## 2026-11-29 上游增量合并

- 扩充公共解析器识别。新增地址按解析器主机精确匹配，省略宽泛的品牌关键词，避免把包含相同名称的机场私有 DNS 过滤掉。国内和国外业务查询沿用原有加密 DNS 出站。
- 继续使用本地加密 DNS 策略，省略上游新增的 `'*': 'system'`。私网规则继续交给现有「直连」组，尊重已选的 IP 版本。原有 GEO、QUIC 和 `MATCH` 策略保留。
- NTP 轮询由 60 秒改为 360 秒，继续使用阿里 NTP 且关闭写入系统时间。
- 本次验证：23 项定制检查通过。原版及适配版上游套件各通过 188 项，包含 ES2026 和 QuickJS。适配仍限于本地完整脚本的两条 hosts 断言。Mihomo v1.19.33 使用测试节点和本地规则集通过 `-t`。以当前订阅离线比较完整及极简模式，实际生成配置只改变 NTP 间隔。未同步设备或测试微信业务。

## 2026-11-30 上游快照更新

- 上游将 Cloudflare DoH 改为裸 IP `1.1.1.1#默认代理`（明文 DNS 经代理），并删除 `cloudflare-dns.com` 的默认 hosts 映射。
- 本分支保留现有的 IP DoH、显式代理出站和 hosts 映射。仅更新上游基线与记录，发布脚本逐字节一致，生成配置行为保持原样。
- 本次验证：23 项定制检查通过。原版与适配版上游套件各通过 188 项，包含 ES2026 和 QuickJS。适配仅涉及本地完整脚本的两条 hosts 断言。Mihomo v1.19.33 使用既有测试配置和本地规则集通过 `-t`。本次未同步设备或实测微信。
