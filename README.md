# 小画家 2.2.0

小画家把角色、动作、取景和画法组合成当前这张图需要的绘制指令，再使用宿主提供的图像生成工具完成绘画。合集保留 **44 套独立画法：42 套社区方法的中文原创改写、1 套用户参考图提炼画法，以及 1 套原版复古独立游戏框架**。支持头像、半身、全身、场景、设定页和指定画幅。

## 统一入口与画法

- 日常统一使用 `little-painter`：例如“潦草一点画个绿发戴帽少女，全身蹲着，2:3”。
- 插件只注册 `little-painter` 一个技能。复古独立游戏手绘与其他43套画法同级选择，按当前描述、参考和用途匹配；原始21节全文作为来源资料保留。
- 半身、全身、场景、设定页已改为主入口内部按需读取的构图资料，不再单独注册技能。旧分支名称的直接调用改由 `little-painter` 加自然语言取景说明替代。
- 插件内部包名继续使用 `retro-character-portrait`，以保持原插件身份；中文展示名仍为“小画家”。

## 安装与兼容

ZIP 内只有一个顶层目录 `retro-character-portrait/`。完整解压这个目录，保留其中的清单、`skills/` 和 `assets/`，不要只拷出单张风格卡。

| 宿主 | 清单与安装方式 |
| --- | --- |
| 当前 ChatGPT 账号 | 使用原来的“小画家”插件入口，更新后无需另建插件。 |
| Codex / 支持 Agent Plugins 的宿主 | 根 `plugin.json` 使用 Agent Plugins 1.0；同时保留 `.codex-plugin/plugin.json`。本地可将完整目录放在项目的 `plugins/retro-character-portrait/`，再由项目或个人 marketplace 的 `source.path` 指向它。个人 marketplace 位于 `~/.agents/plugins/marketplace.json`；仅解压到任意 `plugins/` 目录不会自动完成注册。 |
| Google Antigravity | 专用 `.antigravity-plugin/plugin.json` 提供中文名、图标和 3 条快捷提示词。可用 `agy plugin install /absolute/path/retro-character-portrait` 安装；项目级目录为 `<workspace>/.agents/plugins/retro-character-portrait/`，全局目录为 `~/.gemini/config/plugins/retro-character-portrait/`。 |

三份清单同步包名、版本、作者和快捷提示词。Agent Plugins 1.0 根 Schema 不接受 `displayName`、`logo`、`suggestedPrompts` 等额外字段，因此这些字段分别放在各宿主支持的位置。Antigravity 优先读取自己的专用清单。相关格式已按官方文档和 Schema 核验；Antigravity 客户端实际运行仍需在目标机器验证。

生图、联网检索和图片编辑能力由宿主提供，本包不捆绑模型、付费 API 或账号凭据。图像工具不可用时会说明当前阻碍。只有工具明确支持原生 alpha 透明参数时才请求透明输出；否则使用纯白 `#FFFFFF`。

官方格式与安装说明：[Agent Plugins Schema](https://agent-plugins.org/schemas/1.0.0/plugin.schema.json)、[OpenAI 本地插件](https://developers.openai.com/plugins/build/plugins)、[Antigravity 插件构建](https://antigravity.google/docs/build-plugins)、[Antigravity 插件安装](https://antigravity.google/docs/plugins)。

## 画法目录

- 打开 [离线目录](assets/catalog/index.html) 即可浏览、筛选和组合提示词，无需联网，也不加载外部脚本、样式、字体或图片。
- [完整文字目录](assets/catalog/catalog.md) 便于阅读与检索；[画法索引](skills/little-painter/references/style-index.md) 供入口按需选用。
- 点击作者或出处链接才会前往外部网站。链接是来源记录，不能保证外部页面长期可用。
- 四套仅有文字依据的画法明确标注“收录时仅依据文字提炼”。目录的证据状态保留实际核查程度。

## 44 套画风图册

[打开离线图册](assets/catalog/gallery.html)。这四张初音未来同人示例覆盖全部 44 套画法，可按图上的中英短标签与编号选画法。安装小画家后也可以说“给我看画风图册”或“用图册第42号画法画……”。初音未来角色授权及署名见[图册说明](assets/catalog/gallery/README.md)。

<details>
<summary>展开四张画风对照图</summary>

| 01–11 | 12–22 |
| --- | --- |
| ![画风 01–11](assets/catalog/gallery/miku-01-11.webp) | ![画风 12–22](assets/catalog/gallery/miku-12-22.webp) |
| **23–33** | **34–44** |
| ![画风 23–33](assets/catalog/gallery/miku-23-33.webp) | ![画风 34–44](assets/catalog/gallery/miku-34-44.webp) |

</details>

## 本次画法更新

“撞色”现指向“色块动漫海报”：保留角色肤色和动漫五官，以大面积平涂、选择性细线、结构性阴影与轻微印刷质感表现人物。支持头像、半身、全身、场景和设定页；白底或透明要求优先于海报背景。原“三色硬切肖像”的 ID 和旧名称别名保留用于兼容，执行内容已替换。新提示依据用户参考图观察提炼，图册第42幅展示该画法的生成示例；该次改写只涉及这套画法。

## 数量与构图

“画五张不同风格的原创角色”默认生成五张独立图，每张只使用一种画法。只有明确要求拼图、对照页、三视图或多格排版时才把多个视图放在同一张图里。画幅、景别、人物数、视图数和输出张数分别处理。

## 来源与维护

社区资料只用于方法提炼、作者署名与来源追溯。包内不包含外部原图、外部原提示词全文或个人邮箱；调用示例使用通用原创角色描述。原版 21 节框架保留在统一入口内部的 [来源归档](skills/little-painter/references/universal-character-illustration.md)。

画法唯一数据源是 [styles.json](skills/little-painter/catalog/styles.json)。风格卡、索引、文字目录和离线 HTML 均由维护源码包中的构建脚本生成；维护时修改数据源后重新构建与校验，勿手工修改生成副本。构建、检查脚本不属于运行时插件包。
