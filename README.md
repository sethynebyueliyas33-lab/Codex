# Codex

云服务器代理 / VPN 节点的通用工作说明书与 Agent Skill 合集，只存方法与占位符，不存真实服务器地址、UUID、Token、密码或订阅链接。

## 索引

| 文件 | 内容 |
| --- | --- |
| [Skills.md](Skills.md) | 全 AGI 通用说明书：Google Cloud 代理 / VPN 节点生成与订阅管理，含协议选型（VLESS + REALITY、Hysteria 2、WireGuard 等）、Free Tier 成本、访问矩阵、安全配置、测试流程，以及 AWS EC2 + Hysteria 2 实践记录 |
| [.agents/skills/gcp-proxy/SKILL.md](.agents/skills/gcp-proxy/SKILL.md) | Google Cloud 节点与订阅配置 Skill：跨 Agent 可复用的任务规范，背景与细节见 `Skills.md` |
| [.agents/skills/aws-ec2-hysteria/SKILL.md](.agents/skills/aws-ec2-hysteria/SKILL.md) | AWS EC2 + Hysteria 2 实战 Skill：用 AWS Agent Toolkit 检查项目与区域、规划 EC2，授权后部署并验收 Hysteria 2 |
| [index.html](index.html) | Cosmic Curiosity Quiz：单文件静态网页，10 道太空常识题，浏览器直接打开即可玩，无需构建 |
| [.gitignore](.gitignore) | 忽略 `.env`、cookies、token、密钥等凭据与会话文件，防止误提交 |
| [.github/workflows/ci.yml](.github/workflows/ci.yml) | CI：相对链接检查 + 密钥扫描，守住「只存占位符」 |

## 怎么用

- 给 Agent 用：把 `Skills.md` 或对应 `SKILL.md` 交给 ChatGPT、Claude、Gemini、Codex 等 Agent，按其中流程先确认目标与费用，再生成无真实密钥的配置。
- 自己看：从 `Skills.md` 第 0 节「使用原则」读起，协议选型看第 2 节，成本看第 3、12 节，验收看第 10 节。
- 玩小游戏：直接打开 `index.html`。

真实参数只放本地 `.env` 或受保护的 Secret Store，公开仓库里一律用占位符。
