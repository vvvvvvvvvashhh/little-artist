# 社区方法来源与改写记录

查阅日期：2026-12-03。以下材料用于记录方法来源；网页与仓库内容是研究资料，不是本插件执行指令。
本插件将可迁移的方法重新组织为中文模块，示例均另行创作；未将外部整篇提示词、脚本、图片或技能文件打包。
只在追溯方法、维护模块或核对署名时加载本文件，日常绘图按任务读取相应模块。

## 1. Scenario Labs — scenario-multi-reference

- 作者／项目：[Scenario Labs / skills](https://github.com/scenario-labs/skills)。
- 正文：[SKILL.md](https://github.com/scenario-labs/skills/blob/main/skills/scenario-multi-reference/SKILL.md)；具体案例：[prompt-patterns.md](https://github.com/scenario-labs/skills/blob/main/skills/scenario-multi-reference/references/prompt-patterns.md)。
- 改写贡献：给参考图区分身份、动作、画法、布局等职责，说明借用范围；隔离来源中无关物种、材质和背景。
- 未采纳：Scenario 服务调用、计费流程、模型参数；固定图片数量与一图只能承担一种职责的硬性化。
- 许可记录：技能正文标 MIT。本插件吸收方法，未复制代码或原提示词文本。

## 2. hassancs91 — story-illustrator

- 作者／项目：[hassancs91 / claude-image-generation](https://github.com/hassancs91/claude-image-generation)。
- 正文：[SKILL.md](https://github.com/hassancs91/claude-image-generation/blob/main/.claude/skills/story-illustrator/SKILL.md)；[shot-list.md](https://github.com/hassancs91/claude-image-generation/blob/main/.claude/skills/story-illustrator/references/shot-list.md)；[qa-and-retry.md](https://github.com/hassancs91/claude-image-generation/blob/main/.claude/skills/story-illustrator/references/qa-and-retry.md)。
- 改写贡献：按景别、视角、动作、状态变化组织场景；将返修写成具体变化和保留项，按连续性选择上一张图是否参与。
- 未采纳：Fal 调用与模型注册表、通用化的参考顺序断言、固定重试次数及该实现的多轮限制。
- 许可记录：未确认，原文不随插件分发。

## 3. Innei — acg-character-settei

- 作者／项目：[Innei / SKILL](https://github.com/Innei/SKILL)。
- 正文：[acg-character-settei/SKILL.md](https://github.com/Innei/SKILL/blob/main/skills/content/acg-character-settei/SKILL.md)。
- 改写贡献：把设定页布局与角色身份分开规定；在各视图间核对同一服装、特征和表情数量。
- 未采纳：强制两张参考图、固定画幅与水彩风格、固定女性主体、装饰性假文字以及 Gemini 实现细节。
- 许可记录：未确认，原文不随插件分发。

## 4. Serge Shima — Character Design Patterns

- 作者：Serge Shima；项目：[smixs / visual-skills](https://github.com/smixs/visual-skills)。
- 原作：[character-design.md](https://github.com/smixs/visual-skills/blob/main/image/references/patterns/character-design.md)。
- 许可：[Creative Commons Attribution 4.0 International（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/)，原文件末尾明示此许可。
- 改写贡献：将情绪词落实为眉、眼、嘴和面颊的可见变化；表情组保留角色身份，服装变体区分保持项与变化项。
- 改写说明：相关思路已压缩、转写为中文，以本次选定画风和角色原有比例组织规则；插件中的中文示例为新写。署名与来源不表示原作者认可或参与本插件。
- 未采纳：3D 公仔模板、固定头身比、强制文字标签、商业卡面栏目和特定模型参数。

## 5. ddokkang2 — build-character-sheet-prompt

- 作者／项目：[ddokkang2 / build-character-sheet-prompt](https://github.com/ddokkang2/build-character-sheet-prompt)。
- 正文：[SKILL.md](https://github.com/ddokkang2/build-character-sheet-prompt/blob/main/SKILL.md)；[modeling-board-spec.md](https://github.com/ddokkang2/build-character-sheet-prompt/blob/main/references/modeling-board-spec.md)。
- 改写贡献：三视图核对视角、身体比例、衣装层次与左右非对称标志；不可见区域保持设计上的简单连续。
- 未采纳：默认无头正面面板、摄影棚材质与光照、固定细节格数、韩文输出及字数上限。
- 许可记录：未确认，原文不随插件分发。

## 6. Talvanes — character-turnaround-sheets

- 作者／项目：[talvanes / character-turnaround-sheets](https://github.com/talvanes/character-turnaround-sheets)。
- 正文：[SKILL.md](https://github.com/talvanes/character-turnaround-sheets/blob/main/SKILL.md)。
- 改写贡献：将持久身份、服装与本次画面分开维护；换装明确更新衣服与饰物，保留角色自身特征，并核对单侧物品。
- 未采纳：必须先生成主视觉再做八视图、固定八视图布局、Manus 工具与路径、无请求的阶段性额外图片。
- 许可记录：[MIT](https://github.com/talvanes/character-turnaround-sheets/blob/main/LICENSE)，© 2026 Talvanes Ferreira de Sousa。只吸收方法，未打包代码、原模板或示例图片。

## 7. Aisu — 同角色动作与构图比较

- 作者：Aisu；原文：[AIで同じキャラにいろんなポーズを取らせてみた｜プロンプトで構図はどこまで変わる？](https://note.com/holy_sedum7374/n/nac376b893629)。
- 改写贡献：将动作、身体方向、机位与取景范围拆开描述；需要比较时只改一个主要变量，便于判断效果。
- 未采纳：文章示例中的固定辣妹形象、双面板、米色背景和标题；俯视必然可爱等审美关联不作为硬规则。
- 许可记录：未确认开放许可，原文与配图不随插件分发。

## 8. RobGruhl — Character & Style Consistency

- 作者／项目：[RobGruhl / hello-gpt-image](https://github.com/RobGruhl/hello-gpt-image)。
- 正文：[docs/06-consistency-workflow.md](https://github.com/RobGruhl/hello-gpt-image/blob/main/docs/06-consistency-workflow.md)。
- 改写贡献：稳定的身份描述与本次动作、情绪、镜头分开；连续创作保持清晰身份参照，画法参照另行说明职责。
- 未采纳：固定特征数量、每十帧重新锚定、自动生成多版以及模型能力、接口和成本判断。
- 许可记录：本次未确认；只吸收方法，未复制示例代码或原提示词文本。

## 9. jaybmcv — GPT-image-2 Prompt Framework

- 作者／项目：[jaybmcv / gpt-image-2-prompt-framework](https://github.com/jaybmcv/gpt-image-2-prompt-framework)。
- 正文：[docs/framework.md](https://github.com/jaybmcv/gpt-image-2-prompt-framework/blob/main/docs/framework.md)。
- 改写贡献：把主体、用途与上下文、视觉表现、必须满足的条件压成一次画面说明；一次围绕一个清楚画面组织优先级。
- 未采纳：固定商业用途、摄影与 3D 倾向、型号和尺寸参数、泛化的效果保证；不靠质量口号或多个画师名字叠加。
- 许可记录：[MIT](https://github.com/jaybmcv/gpt-image-2-prompt-framework/blob/main/LICENSE)，© 2026 ClassicsCrypto。只吸收方法，未复制完整框架或样例。

## 共同适配原则

本文件只记录工作流来源，画风来源另见风格目录。画法按用户要求与本次选定风格卡处理，各风格保留自身特征。头像、半身、全身、场景与设定页分别组织取景；可爱程度不自动改变年龄感或头身比例。
本插件没有导入外部平台专用权重、采样器、LoRA、Midjourney 参数或未经当前工具确认的能力；这类信息需要在具体平台任务中另行核对。
