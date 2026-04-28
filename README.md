# grok.mrs

适用于 **Mihomo / Clash.Meta** 的 Grok / xAI 域名规则集（MRS 格式）。

## 包含范围

当前规则只包含 Grok / xAI 的**第一方域名**：

- `+.grok.com`
- `+.x.ai`

这样可以覆盖常见的：

- `grok.com`
- `assets.grok.com`
- `x.ai`
- `api.x.ai`
- `accounts.x.ai`
- `console.x.ai`
- `docs.x.ai`
- `management-api.x.ai`
- `grok.x.ai`
- `images-public.x.ai`
- `imagine-public.x.ai`

> 默认**不包含** `x.com` / `twitter.com` / `twimg.com` / `t.co`，避免把整个 X/Twitter 也一起分流。如果你登录或使用流程依赖 X 平台，请自行额外添加对应规则。

## 直接使用

```yaml
rule-providers:
  grok:
    type: http
    behavior: domain
    format: mrs
    url: https://raw.githubusercontent.com/buddhism5080/grok-mrs/main/grok.mrs
    path: ./ruleset/grok.mrs
    interval: 86400

rules:
  - RULE-SET,grok,🚀 节点选择
```

把 `🚀 节点选择` 改成你自己的策略组名称即可。

## 源文件

- `grok.yaml`：可读源规则
- `grok.mrs`：Mihomo 二进制规则集

## 生成方式

使用 Mihomo 自带的 `convert-ruleset`：

```bash
mihomo convert-ruleset domain yaml grok.yaml grok.mrs
```

## 说明

这个仓库走的是**尽量小而稳**的策略：

- 只收 Grok / xAI 第一方域名
- 用 `+.grok.com` 和 `+.x.ai` 做未来兼容
- 不把非必要平台域名一并打包进去
