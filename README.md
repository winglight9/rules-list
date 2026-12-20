# 自维护分流规则集（Surge & Mihomo 双端通用）

本仓库用于统一维护个人常用的通用分流规则，**一处修改、Surge 与 Mihomo（Clash）全部模板同步生效**，彻底消除多端规则漂移。

## 规则集清单

| 文件名 | 建议策略 | 用途说明 |
| :--- | :--- | :--- |
| `AI-US-Clean.list` | 固定美西纯净节点 | Claude / MCP / Sora / Grok / Perplexity / Cursor / 支付风控 / Google Health 等 |
| `Apple-Relay-Siri.list` | 固定美西纯净节点 | Apple Private Relay、Siri、Apple Intelligence、Apple News 与海外天气（须排在 `Apple.list` 之前） |
| `Apns.list` | 固定美西纯净节点 | Apple APNs 推送专属域名与官方网段（已移除宽泛 `akadns.net`） |
| `Direct-Custom.list` | `DIRECT` | 汇丰全家桶（含 Reward+ 与风控 SDK）、ZA Bank、微信小程序补丁、国内直连补丁（须排在 `ProxyGFWlist` 之前） |
| `Proxy-Custom.list` | `🚀 节点选择` | Apple TV+ 代理特例、港美券商补充、常用海外工具与游戏 |
| `Block-Custom.list` | `REJECT` | Kindle 固件拦截、B 站 PCDN 拦截等 |
| `Privacy-Trackers.list` | `🛡️ 广告过滤` / `🔒 隐私防护` | 常见商业隐私埋点与行为追踪域名 |

## 维护原则
1. **双端通用格式**：统一使用 Surge / Mihomo `classical` 纯文本语法（无策略后缀），两端直接通过 `RULE-SET` / `rule-providers` 引用。
2. **隐私红线**：本仓库为公开仓库，**严禁**写入个人自建域名、自建服务器 IP、家庭内网网段、本机进程路径或任何密钥；上述内容统一保留在 S-UI 主模板内联。
3. **后续维护**：新增通用直连、代理、AI 或拦截域名时，优先提交到本仓库对应 `.list` 文件并附简短注释；客户端更新外部资源后即可自动生效。
