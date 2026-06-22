# Seedance Original Storyboard

面向 AI 视频创作的 Codex skill：把小说、故事梗概或剧本转成可执行的生产蓝图，包括事实账本、资产规划、叙事单元、镜头表、生成提示词和连续性审核。

## 能力

- 提炼人物、场景、道具、动作与连续性事实，避免后续镜头漂移。
- 将故事按情绪和目标变化拆为可制作的叙事单元。
- 生成角色、场景与道具资产档案，以及带时长、构图、动作、运镜和声音的镜头表。
- 为文本、图片、视频和音频驱动的生成任务编写可控提示词。
- 提供 Seedance 2 多模态适配：素材职责分配、`@图片` / `@视频` / `@音频` 引用、续写、编辑、融合、卡点与一镜到底。
- 在交付前核查时长、方向、服装、道具、声音和参考素材的一致性。

## 安装

将仓库克隆到 Codex skills 目录：

```powershell
git clone https://github.com/cyf84/seedance-original-storyboard.git "$env:USERPROFILE\.codex\skills\seedance-original-storyboard"
```

重启 Codex，或在新会话中使用该 skill。

## 使用

例如：

```text
使用 $seedance-original-storyboard 将这份故事大纲转为 60 秒竖屏 AI 短剧的资产包、镜头表和 Seedance 2 提示词。
```

主入口是 [SKILL.md](SKILL.md)。Seedance 2 的具体适配规则位于 [references/seedance2-adapter.md](references/seedance2-adapter.md)。

## 第三方声明

`references/seedance2-adapter.md` 改编自 [dexhunter/seedance2-skill](https://github.com/dexhunter/seedance2-skill) 的 MIT 许可内容。完整版权声明和 MIT 许可证分别见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 与 [LICENSES/dexhunter-seedance2-skill-MIT.txt](LICENSES/dexhunter-seedance2-skill-MIT.txt)。
