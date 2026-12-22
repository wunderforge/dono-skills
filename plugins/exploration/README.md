# Exploration

用 [Exploration](skills/exploration/SKILL.md) 讨论一个想法、比较设计、验证假设。用 [Distill](skills/distill/SKILL.md) 单独精简已有文档。两者共用一个插件，Distill 可以独立使用，无需先跑探索流程。

## 在当前用户的 Codex 中安装

首次添加这个市场源时运行

```powershell
codex plugin marketplace add wunderforge/dono-skills --ref main
```

如果已经添加了同名 Git 市场源，改为运行 `codex plugin marketplace upgrade dono-skills` 更新目录。使用本地目录作为市场源时，请先确认该目录包含新版插件。

```powershell
codex plugin add exploration@dono-skills
codex plugin list --marketplace dono-skills
```

确认列表中显示 `exploration@dono-skills` 已安装且启用。新开会话，分别试用下面两条请求。只想安装 Distill 的用户可以在支持 Agent Skills 的宿主中单独安装 [skills/distill](skills/distill) 目录。整包已包含它，无需重复安装。

## 使用示例

- `$exploration 一起探索社区图书角的借阅方式。只有两位志愿者，先讨论，不改文件。`
- `$distill 把这段话改成值班手册的一条规则：我们讨论过周五是否提前关门。最终决定每周五 17:00 闭馆，考试周例外，延至 20:00。`

第二条应保留周五、两个时间和考试周例外，省去讨论过程。也可以自然语言提出请求，是否自动选择技能取决于宿主。

## 运行边界

本版用 Skill 指令引导自检，按需提供[独立评审与对照实验流程](skills/exploration/references/validation.md)。不安装全局 Hook，不常驻监听，不默认发起额外模型调用。独立评审需要宿主支持和相应授权。包内无可执行脚本、凭据或服务依赖。

[合成行为测试](../../evaluations/exploration/behavior.md)与运行指令分开，供安装后验收。
