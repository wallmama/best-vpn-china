# 2026 中国翻墙与科学上网指南：VPN、商业机场与自建代理

本仓库持续记录中国大陆网络环境下可用的跨境连接方案、抗审查代理协议演进及实用排错工具，面向需要稳定访问海外开发文档、AI 服务与学术资源的长期用户。

> 最近更新：2026-12-19 · 方案状态随网络环境变化，欢迎 Star 关注更新。

## 2026 主流方案速览

经过多年深度包检测（DPI）与主动探测升级，早年的 SSR（已停更）、蓝灯以及多数未做专项混淆的传统国际大厂 VPN（如 ExpressVPN、NordVPN、Surfshark、Mullvad）在国内的直连可用率已大幅下降，不再建议作为主力。

目前实测最稳妥的思路按技术门槛分为三类：

| 方案类型 | 核心技术 | 优点 | 注意事项 | 详细实测参考 |
| :--- | :--- | :--- | :--- | :--- |
| 抗干扰商业 VPN | 私有混淆协议 / 专用客户端 | 下载即用、免折腾配置、覆盖多设备 | 价格偏高，敏感期仍可能出现波动 | [2026 中国可用 VPN 实测汇总](https://www.wallmama.com/best-vpn-china/) |
| 商业机场（订阅制） | 国内入口 + IPLC/IEPL 专线 + Clash/Sing-box | 晚高峰速度快、延迟低、分流灵活、性价比高 | 需筛选运营时间长、线路冗余好的服务商 | [2026 商业 Clash 机场线路对比](https://www.wallmama.com/best-paid-clash-services/) |
| 独立 VPS 自建 | VLESS Reality / Hysteria 2 + 优化线路 VPS | 独享 IP 无连坐风险、完全掌控日志与规则 | 需基础 Linux 运维能力，需选对回程线路 | [2026 抗干扰自建 VPS 线路指南](https://www.wallmama.com/best-vps-to-bypass-gfw/) |

如果你追求接近全年 99%+ 的高可用体验，建议永远不要把鸡蛋放在同一个篮子里，最稳的组合通常是「一套主用方案（商业机场或高稳定商业 VPN，如 [Astrill 实测评估](https://www.wallmama.com/astrill-china-review/)）+ 一套独立备用方案（自建节点或国际漫遊 eSIM）」。

## 在线技术文档与纯前端离线工具

为了方便查阅协议细节和本地排查节点配置，配套维护了一套纯静态、无追踪的在线技术文档和离线工具箱（全部在浏览器本地运行，零数据上传）：

- [2026 跨境网络代理协议与连接技术参考](https://wallmama.github.io/)：2026 线路选型、协议分层与常见故障排查顺序
- [主流抗审查协议技术对比](https://wallmama.github.io/protocols/)：VLESS Reality、Hysteria 2、Trojan、AnyTLS 与 WireGuard 传输层与抗探测特性速查
- [纯前端代理离线工具箱（3 合 1）](https://wallmama.github.io/tools/)：
  - [节点链接离线解析器](https://wallmama.github.io/tools/uri-parser/)：本地解析 `vless://`、`vmess://`、`trojan://`、`ss://`、`hy2://`、`tuic://` 链接，一键导出 Clash Meta YAML 与 Sing-box JSON 片段
  - [Base64 订阅批量解码器](https://wallmama.github.io/tools/sub-decoder/)：本地批量还原 Base64 订阅原文、统计协议构成、去重并按关键词筛选导出
  - [Clash Meta / Sing-box 分流规则生成器](https://wallmama.github.io/tools/clash-rules/)：可视化勾选 GitHub 开发生态、AI 服务、海外流媒体与国内直连白名单，直接生成标准规则片段
- 多语言参考：[繁體中文（台灣赴陸 eSIM 與連線指南）](https://wallmama.github.io/zh-tw/) · [English Reference](https://wallmama.github.io/en/)

## GitHub 访问加速与开发者代理分流实操

国内网络访问 `github.com`、拉取仓库或下载 Release 资源时，常见症状是网页间歇性打不开、`raw.githubusercontent.com` 超时或 `git clone` 速度掉到几十 KB/s。相比修改随时可能失效的本地 Hosts，更稳的做法是把 GitHub 相关域名纳入代理分流：

1. **分流规则覆盖完整域名**：至少将 `github.com`、`githubusercontent.com` 与 `githubassets.com` 加入代理规则组，避免网页能开但图片、脚本或 Release 附件下载失败。可直接打开 [Clash Meta / Sing-box 分流规则生成器](https://wallmama.github.io/tools/clash-rules/) 勾选「开发生态」一键生成配置。
2. **终端 Git 走本地代理端口**：开启系统代理后，终端里的 `git` 命令默认不会自动继承代理（未开 TUN 模式时尤为常见）。假设本地代理客户端混合端口为 `7897`（或常见的 `7890`），可只针对 GitHub 域设置代理，不影响国内仓库：

```bash
# 仅对 github.com 走本地代理（按实际客户端端口修改 7897）
git config --global http.https://github.com.proxy http://127.0.0.1:7897

# 需要取消时执行
git config --global --unset http.https://github.com.proxy
```

3. **SSH 22 端口受阻时改走 443**：如果 `git@github.com` 连接超时，可在 `~/.ssh/config` 中将 GitHub SSH 改为 `Hostname ssh.github.com` + `Port 443`，穿透率通常高于默认 22 端口。
4. **不要盲目使用 GitHub 上的「免费节点 / 免费 VPN」订阅**：公开仓库里流传的免费共享节点普遍存在存活极短、出口 IP 被滥用（容易触发 GitHub、OpenAI、Google 账号风控）以及流量审计风险。若只是想检查某份订阅包含哪些协议或地区节点，建议先粘贴进 [Base64 订阅离线解码器](https://wallmama.github.io/tools/sub-decoder/) 在本地查看，切勿将包含个人密钥的真实订阅提交给不明在线转换网站。

## 各设备接入要点

- **Windows / macOS / Linux**：商业 VPN 直接装官方客户端；订阅或自建节点推荐使用基于 `mihomo (Clash Meta)` 或 `sing-box` 内核的开源客户端，开启规则分流（国内外流量分流）可避免访问国内网站变慢。
- **iPhone / iPad (iOS)**：主流代理客户端（Shadowrocket、Stash、Sing-box）及多数商业 VPN 均不在中国区 App Store 提供，入境或切换前需提前准备外区账号（可参考 [美区 Apple ID 注册与使用说明](https://www.fanqiang.how/guides/us-apple-id/)）。
- **Android**：优先从 Google Play 或项目官方 GitHub Releases 下载客户端 APK，切勿从不明第三方下载站安装所谓「破解版」或「永久免费版」。
- **路由器与智能电视**：适合全屋多设备统一代理或 Apple TV 流媒体场景，优先确认路由器固件（OpenWrt 等）或电视端原生客户端兼容性后再采购。

## 核心避坑与排查清单

1. **入境前完成下载与安装**：进入中国大陆后，几乎所有 VPN 官网、Google Play 与外区应用商店均无法直接访问，请务必提前装好主备两套工具。
2. **敏感时期提前备双协议**：每年大型会议、重要节假日等窗口期容易出现突发阻断或国际出口限速，同时保留一条 TCP（如 VLESS Reality）和一条 UDP/专线备用链路，切换节点比死等有效得多。
3. **远离免费与破解软件**：免费代理普遍存在带宽挤占、日志隐私不明或注入风险；所谓破解版客户端几乎全部带有木马或无法连通服务端。
4. **连接异常优先查这三步**：先核对设备系统时间（误差超过 60 秒会导致 TLS/VMess 握手失败），再用 TCPing 检查目标端口是否通畅，最后把节点链接丢进 [离线解析器](https://wallmama.github.io/tools/uri-parser/) 核对 SNI、PublicKey、UUID 等关键参数是否漏字符。
5. **合规低调使用**：仅用于个人学习、科研、开发与日常工作，切勿在公开社交平台分发、兜售节点或搭建公共代理服务。

## 延伸阅读

- [VLESS Reality 协议原理与实测配置](https://www.wallmama.com/vless-reality-china/)
- [Hysteria 2 协议特性与弱网提速说明](https://www.wallmama.com/hysteria2-china/)
- [WireGuard 在跨境环境中的限制分析](https://www.wallmama.com/wireguard-china/)
- [海外开发与常用效率工具目录（Fanqiang.how）](https://www.fanqiang.how/)
