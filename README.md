# my-clash-rules

纯分流规则仓库，供 Clash Verge Rev（Windows）与 FlClash / Clash Meta for Android（Android）通过 `rule-providers` 自动拉取更新。

> **安全声明**：本仓库**仅包含公开分流规则与 `.mrs` 规则集**，不包含任何代理节点、订阅链接、密码或私有 `hosts` 映射。请勿在本仓库中提交个人内网敏感域名。

## 目录结构

```text
my-clash-rules/
├── rules/
│   ├── my-direct.yaml        # 私人强制直连规则（最高优先级）
│   ├── my-proxy.yaml         # 私人强制代理规则（走 🚀 日常代理）
│   ├── my-reject.yaml        # 私人屏蔽/广告规则（REJECT）
│   └── steam-direct.yaml     # Steam 结账 / 下载管道 / SDR 联机中继直连
└── ruleset/
    └── custom/
        ├── chinamax_domain.mrs   # ChinaMax 编译版域名规则（110,478 条）
        ├── chinamax_ip.mrs       # ChinaMax 编译版 IP 规则（12,556 条）
        └── chinamax_extra.yaml   # ChinaMax 关键词与进程名（27 条）
```

## Raw 直链格式

```text
https://raw.githubusercontent.com/ZFYzzzzz/my-clash-rules/main/<路径>
```

示例：
- `https://raw.githubusercontent.com/ZFYzzzzz/my-clash-rules/main/rules/my-direct.yaml`
- `https://raw.githubusercontent.com/ZFYzzzzz/my-clash-rules/main/rules/my-proxy.yaml`
- `https://raw.githubusercontent.com/ZFYzzzzz/my-clash-rules/main/rules/my-reject.yaml`
- `https://raw.githubusercontent.com/ZFYzzzzz/my-clash-rules/main/rules/steam-direct.yaml`
- `https://raw.githubusercontent.com/ZFYzzzzz/my-clash-rules/main/ruleset/custom/chinamax_domain.mrs`
- `https://raw.githubusercontent.com/ZFYzzzzz/my-clash-rules/main/ruleset/custom/chinamax_ip.mrs`
- `https://raw.githubusercontent.com/ZFYzzzzz/my-clash-rules/main/ruleset/custom/chinamax_extra.yaml`

## 使用与更新

- 直接在 GitHub 网页编辑 `rules/*.yaml` 提交（或在电脑运行 `Push-Rules-To-GitHub.ps1` 推送）。
- 手机和电脑的 Mihomo 客户端会在配置周期内自动拉取更新，或在「外部资源 / 规则集」中手动点一次刷新即可立刻生效。
