# EasyBot Hello Rules（`easybot-hello-rules`）

EasyBot 官方规则示例插件（声明式规则包，`kind: rules`）。覆盖 **Guard / Transform / Observe** 三种模式与六类常见场景，由 EasyIndie 发布者密钥签名（`plugin.sig.json`）。

| 文件 | 模式 | 场景 |
|---|---|---|
| `rules/01-guard-sensitive-words.yaml` | guard | 敏感词拦截（`failPolicy: closed` + EasyIndie 授权） |
| `rules/02-guard-message-filter.yaml` | guard | 群内禁止视频 |
| `rules/03-transform-command-alias.yaml` | transform | 命令别名（`/h` → `/help`） |
| `rules/04-transform-auto-reply.yaml` | transform | 帮助自动回复 |
| `rules/05-transform-keyword-routing.yaml` | transform | 关键词路由（tag + metadata） |
| `rules/06-transform-group-welcome.yaml` | transform | 群欢迎语 |
| `rules/07-observe-audit.yaml` | observe | 审计日志（命中日志记录，不影响主流程） |

## 安装

```bash
# 管理后台「插件」页 → 市场搜索 easybot-hello-rules → 安装（需 EasyBot >= 0.0.57，规则包市场分发支持）
easybot plugin install EasyIndie/easybot-hello-rules

# 离线安装（发布资产 easybot-hello-rules-1.0.0-rules.zip）
easybot plugin install easybot-hello-rules --file easybot-hello-rules-1.0.0-rules.zip

# 或直接指向本仓库源码目录（开发/非生产；plugin.sig.json 已随仓库提供）
easybot plugin install easybot-hello-rules --file .
```

安装后规则即时热加载；在管理后台「规则」页可查看/启停/查看命中日志。
规则包为声明式数据（无可执行代码），安装时通过 DSL 校验器 + `RulePackSignature`（`plugin.yaml + rules/**/*.yaml` 规范化摘要）验签。

## 发布（维护者）

`publish.yml` 工作流在手动触发时：用 secret `PUBLISHER_PRIVATE_KEY` 重新签名、生成
`easybot-hello-rules-<version>-rules.zip` 与 `easybot-plugin.json`（含 `kind: rules` 与
`artifacts.rules`），发布 GitHub Release。规则包 YAML 修改后必须重新发布（摘要变化会使旧签名失效）。

## 相关

- EasyBot 主仓：https://github.com/EasyIndie/EasyBot
- 规则包 DSL / 签名文档：`docs/16 plugin-guide.md`（EasyBot 主仓）
- 官方适配器示例：https://github.com/EasyIndie/easybot-hello-adapter
