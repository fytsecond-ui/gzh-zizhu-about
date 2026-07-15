# 主题索引与选择决策表

本表是主题信息的**单一来源**。工作流第 1 步据此向用户展示选项，第 2 步据"组件库文件"列读取对应库，下划线标记时据"正文下划线 CSS"列取值。

每个主题的**英文标识**（用于产物命名 `{中文名}({标识}).html`、Agent 引用）= "组件库文件"列去掉 `theme-` 前缀与 `.md` 后缀。展示给用户仍用中文名。

## 已注册主题

| 主题 | 主色 | 适用场景 | 组件库文件 | 正文下划线 CSS |
|------|------|---------|-----------|---------------|
| 摸鱼绿 | `#059669` emerald | 教程、测评、清单、工具盘点（卡片丰富、信息密度高，默认推荐） | `references/theme-moyu-green.md` | `border-bottom:2px solid #A7F3D0;font-weight:600;` |
| 红白色系 | `#DC2626` 正红 | 深度分析、观点、力量感话题（经典编辑风，编号章节+引言卡+签名区，红色克制点睛） | `references/theme-red-white.md` | `border-bottom:2px solid #FECACA;font-weight:600;` |
| 石墨极简风 | `#52525B` 石墨灰 | 设计、科技评论、专业观点、高端品牌（极简克制、留白理性、全灰阶） | `references/theme-graphite-minimal.md` | `border-bottom:2px solid #52525B;font-weight:600;` |
| 留白禅意风 | `#4A5D52` 墨绿 | 禅意冥想、极简生活、深度随笔、艺术留白（呼吸感最强） | `references/theme-zen-whitespace.md` | `border-bottom:1.5px solid #B5C8BC;font-weight:500;` |
| 摸鱼票据风 | `#059669` emerald | 测评、工具对比、创意评测（票据/门票视觉隐喻，星级评分+编号+硬阴影卡片） | `references/theme-moyu-ticket.md` | `border-bottom:2px solid #A7F3D0;font-weight:600;` |
| 橄榄手记 | `#1e1f23` 墨黑（配橙 `#ed7b2f`） | 内刊手记、深度评测、案例复盘、系统性说明文档（编辑部内刊质感，分节形式多样，信息密度偏高） | `references/theme-olive-journal.md` | `border-bottom:2px solid #ed7b2f;font-weight:600;` |
| 国美·水墨清韵 | `#1A1A1A` 浓墨（配朱砂 `#C23B22`） | 深度随笔、文化评论、艺术鉴赏、读书笔记（水墨五色、极致留白、宣纸质感，中文大写编号，全篇仅 1~2 处朱砂红印章点缀） | `references/theme-ink-elegance.md` | `border-bottom:1.5px solid #B8B0A8;font-weight:500;` |
| 国美·朱印雅致 | `#B5412B` 朱红 | 文化评论、国学导读、品牌故事、匠人记（印章文化为核心视觉语言，朱红方框编号，暖白底+少量朱红，典雅庄重有仪式感） | `references/theme-vermillion-seal.md` | `border-bottom:1.5px solid #D4A69A;font-weight:500;` |
| 国美·青石幽蓝 | `#3B6B8A` 石青（配暖铜 `#C49A6C`） | 深度思考、知识分享、人文社科、学术札记（青瓷/石青色系，冷调幽静，圆点编号，暖铜点缀收尾，文人气质） | `references/theme-azure-stone.md` | `border-bottom:1.5px solid #A0BCC8;font-weight:500;` |
| 墨·境 | `#0D0D0D` 焦墨（配金铜 `#A8885A`） | 深度随笔、文化评论、艺术鉴赏、展览评介（美术馆画册级水墨美学，墨分五色体系，墨底反白大卡，96px 超大留白，全篇最高级） | `references/theme-ink-realm.md` | `border-bottom:1.5px solid #D6D6D6;font-weight:500;color:#333333;` |

## 选择建议

- **用户选择制**：用户没指定主题时，把本表全部主题列给用户选（中文名 + 适用场景），不替用户定；最贴合题材的主题可标"（推荐）"放第一位。
- 全自动模式（用户明说"直接排"）才自动选：默认第一行主题，题材明显契合其它主题时选契合项并在交付时说明理由。
- 同一篇文章只用一套主题，不混搭。

## 下划线色值的权威性

正文关键词下划线一律用上表"正文下划线 CSS"列的值。组件库里可能有浅色下划线变体，那是可选样式；**正文关键词标记以本表为单一权威来源**，避免双轨。

## 新主题登记流程

1. 把主题组件库写入 `references/theme-{英文标识}.md`（格式要求见 SKILL.md「添加新主题的规范」）。
2. 在上表登记一行；首个/最常用主题放第一行作为默认推荐。
3. 跑 `python3 scripts/component_lint.py .` 确认 0 ERROR。

> 用户想要全新风格时，可走 `references/theme-generator.md` 的自定义主题生成流程：按偏好/参考图生成区块库（预览存 `assets/theme-previews/`），确认后转标准主题库并按上面流程登记。
