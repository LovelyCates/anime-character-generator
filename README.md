# 动漫人物提示词 Skill

为 Codex 整理的动漫人物创作技能，包含九种固定编号画风、完整提示词示例、预览图和人物一致性规则。可以只输出提示词，也可以配合可用的内置图像生成工具生成插画。

## 九种画风

| 编号 | 画风 | 提示词 | 预览 |
| --- | --- | --- | --- |
| 01 | 柔和粉彩立绘 | [查看](references/01-pastel.md) | [图片](assets/previews/01-pastel-character.png) |
| 02 | 咖啡馆时装 | [查看](references/02-cafe.md) | [图片](assets/previews/02-cafe-fashion.png) |
| 03 | 赛博朋克剑士 | [查看](references/03-cyberpunk.md) | [图片](assets/previews/03-cyberpunk-swordsman.png) |
| 04 | 废墟海城机甲 | [查看](references/04-mecha.md) | [图片](assets/previews/04-sea-city-mecha.png) |
| 05 | 街头时装海报 | [查看](references/05-streetwear.md) | [图片](assets/previews/05-streetwear-poster.png) |
| 06 | Q版人物贴纸 | [查看](references/06-chibi.md) | [图片](assets/previews/06-chibi-stickers.png) |
| 07 | 复古黑白三格漫画 | [查看](references/07-manga.md) | [图片](assets/previews/07-manga-story.png) |
| 08 | 夸张喜剧动画 | [查看](references/08-comedy.md) | [图片](assets/previews/08-comedy-mage.png) |
| 09 | 全息投影科幻角色 | [查看](references/09-hologram.md) | [图片](assets/previews/09-hologram-researcher.png) |

## 安装

将仓库克隆到本地 Codex 的个人技能目录：

```sh
mkdir -p ~/.codex/skills
git clone https://github.com/LovelyCates/anime-character-generator.git ~/.codex/skills/anime-character-generator
```

如果目标目录已经存在，先备份已有版本再安装。使用自定义技能目录时，将目标路径替换为对应目录。

## 使用示例

在 Codex 中点名技能，并说明人物、画风和期望结果：

```text
使用 $anime-character-generator，给我第7种复古黑白三格漫画的提示词，先不生成图片。
```

```text
使用 $anime-character-generator，用第4种风格画一位红发男性机甲维修师。
```

```text
使用 $anime-character-generator，将我提供的人物图做成第6种Q版九宫格贴纸，保留发型、服装和配饰。
```

```text
使用 $anime-character-generator，同一个人物分别做成1、5、9三种风格。
```

编号和别名见 [SKILL.md](SKILL.md)。人物的性别、年龄、服装、姿态与场景均可替换。预览中的人物仅用于展示画风。

## 文件结构

```text
anime-character-generator/
├── SKILL.md                 # 技能入口与工作流程
├── agents/openai.yaml       # 界面显示与默认调用提示
├── references/              # 九种画风及完整提示词
└── assets/previews/         # 九张画风预览图
```

## 来源与生成说明

各画风参考文件保留了公开灵感来源链接。当前提示词经过整理改写，预览图由内置图像工具生成；工具未提供模型选择，因此不将这些预览标注为特定模型版本的实测结果。

图像生成遵循当前环境的 imagegen 技能和工具规则；没有图像生成工具时，也可直接使用仓库中的提示词文本。
