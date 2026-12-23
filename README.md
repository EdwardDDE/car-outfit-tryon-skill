# 每周一个 AI 赛道 · 免费开源 Skills 合集

> 欢迎白嫖！本仓库专门汇总《每周一个 AI 赛道》系列教程配套的 **AI 实战带做 Skills + 原版提示词库 + 质检避坑手册**。
> 点右上角 **⭐ Star** 收藏，后续每一期新赛道都会直接更新在同一个仓库里。

---

## 📚 已上线 Skills 目录

| 期数 | Skill 名称 | 适用场景 | 入口文档 | 直接下载 |
| :--- | :--- | :--- | :--- | :--- |
| **第 01 期** | `car-outfit-tryon`（AI 服装带货：车内换装） | 豆包四步车内换装、15 秒竖屏穿搭视频、剪映 5 步出片 | [SKILL.md](skills/car-outfit-tryon/SKILL.md) | [点击下载 ZIP 压缩包](https://github.com/EdwardDDE/weekly-ai-skills/releases/latest/download/car-outfit-tryon-skill.zip) |

---

## 🚀 粉丝 30 秒白嫖上手指南（3 种用法任选）

### 用法一：一键命令行安装（适合 Claude Code / Cursor / Codex / Trae / OpenClaw 等）

```bash
npx skills add EdwardDDE/weekly-ai-skills
```

或者克隆整个仓库后，把 `skills/car-outfit-tryon` 文件夹放到你的工具技能目录（如 `~/.cursor/skills/`、`~/.claude/skills/` 或项目 `.agents/skills/`）。

### 用法二：直接下载 ZIP 压缩包（最适合小白 & 豆包「技能」导入）

1. 点击 [最新 Release 下载 `car-outfit-tryon-skill.zip`](https://github.com/EdwardDDE/weekly-ai-skills/releases/latest/download/car-outfit-tryon-skill.zip)；
2. 解压后得到 `car-outfit-tryon` 文件夹，按你使用的 AI 工具导入 `SKILL.md`（支持直接上传 `.zip` 的平台直接上传即可）；
3. 启动后，直接给 AI 发一句最简单的话：
   > **“带我做一期车内换装带货视频”**
   
   AI 会像视频里的带教老师一样**先和你沟通摸底**（问你做什么品类、手里有什么图），再一步步明确告诉你该上传哪张图、按什么顺序传、怎么放大质检防翻车！

### 用法三：手机/电脑纯用豆包（不用装任何插件）

直接打开 [原版豆包四步提示词库（prompts-verbatim.md）](skills/car-outfit-tryon/references/prompts-verbatim.md)，按 **01 抠图 → 02 男模底图 → 03 换装 → 04 做视频** 顺序复制对应代码块发给豆包即可。

---

## 🗂️ 第 01 期 `car-outfit-tryon` 包含内容

- **[SKILL.md](skills/car-outfit-tryon/SKILL.md)**：一对一互动带做主脑（自动摸底 + 视频同款 6 阶段手把手带做 + 每步要图顺序与验收）
- **[prompts-verbatim.md](skills/car-outfit-tryon/references/prompts-verbatim.md)**：豆包四步 8 段已验证原版提示词（`01-A / 01-B / 02 / 02局部修正 / 03-A / 03-B / 04完整15秒 / 04备选5秒`）
- **[qc-and-troubleshooting.md](skills/car-outfit-tryon/references/qc-and-troubleshooting.md)**：底图必查 3 处、来回切图法、15 秒 8 镜头分镜对照、AI 翻车省额度兜底与剪映 5 步收尾清单

---

## ⚠️ 实用与合规提醒

1. **先试 2 套再批量**：先确认人和车纹丝不动、衣服细节一致，再做满 8 套，避免浪费生成额度。
2. **举一反三**：导入 Skill 后直接告诉 AI“帮我改成女装/情侣装/童装/宠物服饰版本”，即可沿用同一套防翻车流程。
3. **发布合规**：带货发布前请核对素材授权与商品实物一致性，并按平台规则勾选「AI 生成」标识。
