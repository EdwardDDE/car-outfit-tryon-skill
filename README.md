# AI 服装带货：车内换装（一对一带做 Skill）

> 《每周一个 AI 赛道 · 第 01 期》配套免费开源 Skill！
> 完整封装 **豆包四步车内换装实操流程 + 8 段已验证原版提示词 + 质检避坑清单 + 剪映 5 步出片**，导入后 AI 会像带教老师一样**先和你沟通摸底，再一步步告诉你该上传什么图、按什么顺序传、重点检查哪几处**。

---

## 🚀 30 秒免费上手（3 种用法任选）

### 用法一：一键命令行安装（适合 Claude Code / Cursor / Codex / Trae / OpenClaw 等）

```bash
npx skills add EdwardDDE/car-outfit-tryon-skill
```

或者直接克隆本仓库，把 `skills/car-outfit-tryon` 文件夹放到你的工具技能目录（如 `~/.cursor/skills/`、`~/.claude/skills/` 或项目 `.agents/skills/`）。

### 用法二：直接下载 ZIP 压缩包（最适合小白 & 豆包「技能」导入）

1. 点击直链下载：[car-outfit-tryon-skill.zip](https://github.com/EdwardDDE/car-outfit-tryon-skill/releases/latest/download/car-outfit-tryon-skill.zip)
2. 解压后得到 `car-outfit-tryon` 文件夹，按你使用的 AI 工具导入 `SKILL.md`（支持直接上传 `.zip` 的平台直接上传压缩包即可）；
3. 启动后，直接给 AI 发一句最简单的话：
   > **“带我做一期车内换装带货视频”**
   
   AI 会主动问你做什么品类、手里有哪些图，按视频同款 6 阶段一步步带你做出 15 秒竖屏成片！

### 用法三：手机 / 电脑纯小白直接用豆包（无需装插件）

直接打开 [豆包四步原版提示词库（prompts-verbatim.md）](skills/car-outfit-tryon/references/prompts-verbatim.md)，按 **01 抠图 → 02 男模底图 → 03 换装（先 A 试 1 套，再 B 批量）→ 04 做视频** 顺序复制对应代码块发给豆包即可。

---

## 📦 仓库包含内容

- **[skills/car-outfit-tryon/SKILL.md](skills/car-outfit-tryon/SKILL.md)**：一对一互动带做主脑（自动摸底 + 6 阶段手把手带做 + 每步要图顺序与验收）
- **[skills/car-outfit-tryon/references/prompts-verbatim.md](skills/car-outfit-tryon/references/prompts-verbatim.md)**：豆包四步 8 段原版提示词（`01-A / 01-B / 02 / 02局部修正 / 03-A / 03-B / 04完整15秒 / 04备选5秒`）
- **[skills/car-outfit-tryon/references/qc-and-troubleshooting.md](skills/car-outfit-tryon/references/qc-and-troubleshooting.md)**：底图必查 3 处、来回切图法、15 秒 8 镜头分镜对照表、AI 翻车省额度兜底与剪映 5 步收尾清单

---

## 💡 举一反三 & 新手避坑

1. **先试 2 套再批量**：先确认人和车纹丝不动、衣服细节一致，再做满 8 套，不浪费生成额度。
2. **换品不换流程**：导入后可直接告诉 AI“帮我改成女装通勤 / 情侣穿搭 / 宝宝童装 / 宠物服饰版本”，自动沿用同一套防翻车结构。
3. **发布合规**：带货发布前请核对素材授权与商品实物一致性，并按平台规则勾选「AI 生成」标识。
