# Founder Coach

商业教练，面向已经在做生意、接近第一单或正在选下一笔投入的创始人。目标是比别人更早发现、赢得并放大有价值的机会。先判断这轮为了发现机会、了解自己、验证假设、成交，还是加码，不把每个问题都推回调研。

## 在 Codex 安装

```sh
codex plugin marketplace add wunderforge/dono-skills --ref main
codex plugin add founder-coach@dono-skills
```

已添加市场源时直接运行第二条。安装后开一个新会话。可以直接问「两个好机会抢同一周的产能，我该选哪个？」；也可以明确调用 `$founder-coach`。源码在 [skills/founder-coach](skills/founder-coach)，支持按目录安装的 Agent Skills 客户端可以使用同一份规则。

这是 GitHub 自助分发，不是 ChatGPT 官方插件目录上架。包内不包含可执行脚本、MCP 服务、后台监控或账号权限。市场搜索、私有资料读取、外联与执行仍取决于宿主工具及用户授权。

## 验收

[行为测试](../../evaluations/founder-coach/behavior.md) 用合成商业情境检查触发、报价、机会成本和加码决策，不把模型测试当真实成交结果。
