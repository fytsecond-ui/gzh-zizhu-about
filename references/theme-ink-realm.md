# 公众号排版组件库 —— 墨·境（Ink Realm）

> **使用说明**：本组件库为「墨·境」主题，所有组件使用**内联样式**，可直接复制粘贴到微信公众号编辑器。
>
> **设计风格**：美术馆画册级水墨美学。以「墨分五色」（焦·浓·重·淡·清）为完整色阶体系，首创墨底反白开篇大卡 + 墨渐变引用块 + 96px 超大留白 + 24px 衬线大标题。通篇仅见墨色深浅与一抹金铜（`#A8885A`）作落款点睛。极致克制，气韵生动，如同翻阅一本宣纸线装的水墨画册。
>
> **与「水墨清韵」的区别**：水墨清韵是「宣纸上的淡墨小品」，墨·境是「美术馆的大尺幅水墨展」——有墨底反白的戏剧性对比、更大的留白呼吸、更高的字号层级、更深邃的墨色体系。
>
> **公众号平台限制须知**：
> - ❌ 不支持 `<style>` 标签、`<script>` 标签、CSS class
> - ❌ 不支持 `position: fixed/absolute`、`float`
> - ❌ 不支持 `@media` 媒体查询、`@keyframes` 动画
> - ❌ 不支持 `display: grid`
> - ✅ 支持内联 `style` 属性
> - ✅ 支持 `display: flex`（有限支持）
> - ✅ 支持 `linear-gradient`
> - ✅ 支持 `border-radius`、`box-shadow`
> - ✅ 支持 `<section>`、`<p>`、`<span>`、`<strong>`、`<img>` 等基础标签

---

## 设计变量速查表 —— 墨分五色体系

```
─── 墨 分 五 色 ───

焦墨（最深）：      #0D0D0D    用于：墨底反白卡背景、最重要的视觉锚点
浓墨：              #1A1A1A    用于：大标题、核心加粗、章节编号
重墨：              #333333    用于：次级标题、加粗结论
淡墨：              #6B6B6B    用于：正文色，沉稳不刺眼
清墨：              #A0A0A0    用于：署名/说明/旁注/辅助文字

─── 辅 助 色 ───

极淡墨线：          #D6D6D6    用于：细线分隔（清墨之后的痕迹）
墨痕灰：            #E8E5E0    用于：下划线标记色、淡墨渐变终点
素宣白：            #FAF9F6    用于：底色（微暖白，宣纸质感）
墨底色：            #0D0D0D    用于：反白大卡背景
反白字：            #F0EFEB    用于：墨底上的文字（不用纯白，留宣纸温度）
金铜落款：          #A8885A    用于：全篇仅 1~2 处（END 落款、引言署名）

─── 排 版 参 数 ───

正文字号：          15px
行高：              2.1（比常规主题更舒展）
字间距：            0.6px
段落间距：          32px+
章节上下留白：      96px+（极致留白）
内容区边距：        0 24px（左右各 24px，大画幅感）

标题字体：          'Noto Serif SC', 'Source Han Serif SC', Georgia, 'Times New Roman', serif
正文字体：          -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif
```

---

## 组件 1 全局容器

```html
<section style="max-width: 677px;margin: 0 auto;background: #FAF9F6;font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;color: #6B6B6B;line-height: 2.1;letter-spacing: 0.6px;overflow-x: hidden;">

  <!-- 所有组件放在这里 -->

</section>
```

---

## 组件 2 开篇墨底反白大卡（本主题标志性组件）

> **核心视觉**：焦墨底色 + 反白衬线大字 + 金铜署名。如同一面巨幅水墨屏风矗立在文章开头，建立通篇的气场与基调。上下各 64px 内边距，文字 24px（公众号上限），字间距拉至 2px。

```html
<section style="margin: 0 0 64px;padding: 64px 32px;background: #0D0D0D;text-align: center;">
  <p style="font-family: 'Noto Serif SC', 'Source Han Serif SC', Georgia, serif;font-size: 24px;font-weight: 600;color: #F0EFEB;margin: 0 0 40px;line-height: 1.8;letter-spacing: 2px;">
    <span leaf="">墨分五色，意在笔先。</span><br><span leaf="">留白之处，自有山水。</span>
  </p>
  <section style="width: 32px;height: 1px;background: #A8885A;margin: 0 auto 20px;">
    <span leaf=""><br></span>
  </section>
  <p style="font-size: 11px;color: #A8885A;margin: 0;letter-spacing: 3px;">
    <span leaf="">署名占位</span>
  </p>
</section>
```

**效果**：焦墨如夜，反白字如月光洒落宣纸。金铜署名是通篇唯一的暖色，极致点睛。

---

## 组件 3 前言导读区域（三栏竖线分隔，墨色编号）

> 无底色无边框，仅靠浓墨大号中文数字 + 极淡墨竖线 + 超大留白建立结构。

```html
<section style="padding: 0 24px 64px;">
  <p style="font-size: 10px;color: #A0A0A0;margin: 0 0 24px;letter-spacing: 4px;">
    <span leaf="">纲    要</span>
  </p>
  <section style="display: flex;">
    <section style="flex: 1;padding: 0 16px 0 0;">
      <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 28px;color: #1A1A1A;font-weight: 700;margin: 0 0 8px;line-height: 1;letter-spacing: 2px;"><span leaf="">壹</span></p>
      <p style="font-size: 13px;color: #6B6B6B;margin: 0;line-height: 1.6;"><span leaf="">章节要点占位</span></p>
    </section>
    <section style="width: 1px;background: #D6D6D6;margin: 0 16px;">
      <span leaf=""><br></span>
    </section>
    <section style="flex: 1;padding: 0 16px;">
      <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 28px;color: #1A1A1A;font-weight: 700;margin: 0 0 8px;line-height: 1;letter-spacing: 2px;"><span leaf="">贰</span></p>
      <p style="font-size: 13px;color: #6B6B6B;margin: 0;line-height: 1.6;"><span leaf="">章节要点占位</span></p>
    </section>
    <section style="width: 1px;background: #D6D6D6;margin: 0 16px;">
      <span leaf=""><br></span>
    </section>
    <section style="flex: 1;padding: 0 0 0 16px;">
      <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 28px;color: #1A1A1A;font-weight: 700;margin: 0 0 8px;line-height: 1;letter-spacing: 2px;"><span leaf="">叁</span></p>
      <p style="font-size: 13px;color: #6B6B6B;margin: 0;line-height: 1.6;"><span leaf="">章节要点占位</span></p>
    </section>
  </section>
</section>
```

---

## 组件 4 章节分割线（墨渐变横扫线，96px 留白）

> 从焦墨起笔，渐隐至透明，如毛笔横扫宣纸的行笔轨迹。上方 96px 留白。

```html
<section style="padding: 0 24px;">
  <section style="height: 2px;background: linear-gradient(90deg, #0D0D0D 0%, #6B6B6B 30%, #D6D6D6 60%, transparent 100%);margin: 96px 0 0;">
    <span leaf=""><br></span>
  </section>
</section>
```

---

## 组件 5 章节标题组件（超大浓墨编号 + 衬线大标题 + 墨色短横）

> 左侧超大中文大写数字（48px，浅灰水印感）作为背景性视觉锚，右侧衬线标题 24px（公众号上限）。标题下方一条 2px 浓墨短线（28px 宽）。

```html
<section style="margin-top: 96px;margin-bottom: 40px;padding: 0 24px;">
  <section style="display: flex;align-items: flex-end;margin-bottom: 16px;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 48px;color: #E8E5E0;font-weight: 700;margin: 0;line-height: 0.9;letter-spacing: 2px;margin-right: 12px;"><span leaf="">壹</span></p>
    <h3 style="font-family: 'Noto Serif SC', 'Source Han Serif SC', Georgia, serif;font-size: 24px;font-weight: 700;color: #1A1A1A;margin: 0;letter-spacing: 1.5px;line-height: 1.4;">
      <span leaf="">章节标题占位</span>
    </h3>
  </section>
  <section style="width: 28px;height: 2px;background: #1A1A1A;">
    <span leaf=""><br></span>
  </section>

  <!-- 本章节正文内容放在这里 -->

</section>
```

**结语章节变体**（编号用「∞」，淡墨色）：

```html
<section style="display: flex;align-items: flex-end;margin-bottom: 16px;">
  <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 48px;color: #E8E5E0;font-weight: 700;margin: 0;line-height: 0.9;letter-spacing: 2px;margin-right: 12px;"><span leaf="">∞</span></p>
  <h3 style="font-family: 'Noto Serif SC', 'Source Han Serif SC', Georgia, serif;font-size: 24px;font-weight: 700;color: #1A1A1A;margin: 0;letter-spacing: 1.5px;line-height: 1.4;">
    <span leaf="">结语标题占位</span>
  </h3>
</section>
```

---

## 组件 6 正文段落

> **关键规则**：2.1 倍行高、0.6px 字间距，比常规主题更舒展。每段标记 1~2 个关键词，用墨痕灰下划线（7d）标记。正文色为淡墨 `#6B6B6B`——不用深黑，让文字在宣纸上「浮」着。

**基础段落**：

```html
<p style="margin-bottom: 32px;font-size: 15px;line-height: 2.1;text-align: justify;color: #6B6B6B;padding: 0 24px;letter-spacing: 0.6px;">
  <span leaf="">正文内容占位，15px 字号，2.1 倍行高。淡墨色正文在素宣白底上舒展呼吸，每一行都有足够的留白空间。</span>
</p>
```

**带关键词下划线标记的段落**（推荐默认使用）：

```html
<p style="margin-bottom: 32px;font-size: 15px;line-height: 2.1;text-align: justify;color: #6B6B6B;padding: 0 24px;letter-spacing: 0.6px;">
  <span leaf="">正文内容前半部分，引出核心概念，</span>
  <span style="border-bottom: 1.5px solid #D6D6D6;font-weight: 500;color: #333333;"><span leaf="">墨痕下划线标记关键语句</span></span>
  <span leaf="">，后半部分继续阐述。</span>
</p>
```

**标记原则**：
- 每段选 1~2 个关键短语加下划线，克制至极
- 下划线色为极淡墨 `#D6D6D6`，几乎看不见，但带来的文字加重（重墨色 `#333333`）形成层次
- 下划线标记的文字同时变为重墨色，双重强调但仍然克制

---

## 组件 7 正文高亮样式（4 种变体）

> **核心理念**：墨只分浓淡。所有强调仅通过墨色深浅变化实现。金铜色不用于正文强调。
>
> **使用优先级**：
> 1. **7d 极淡墨下划线 + 重墨字色** —— 正文默认标记
> 2. **7a 浓墨加粗 / 重墨加粗** —— 加粗为主
> 3. **7b 墨痕灰底浓墨字标签** —— 核心概念（每篇 ≤3 个）
> 4. **7e 极浅暖灰荧光笔** —— 偶尔用于长句

### 7a. 加粗强调

重墨加粗（默认）：
```html
<strong style="color: #333333;"><span leaf="">重墨加粗强调</span></strong>
```

浓墨加粗（仅限核心锚点，全文 ≤3 处）：
```html
<strong style="color: #1A1A1A;font-weight: 700;"><span leaf="">浓墨加粗，仅用于最核心概念</span></strong>
```

### 7b. 墨痕灰底浓墨字标签

> 极浅灰底 + 浓墨字，如宣纸上被淡墨晕染的区域。

```html
<span style="background: #E8E5E0;color: #1A1A1A;padding: 2px 8px;border-radius: 0;font-weight: 600;font-size: 14px;"><span leaf="">关键词标签</span></span>
```

### 7c. 留空（本风格不设此变体）

> 墨·境不设彩色高亮。一切强调只通过墨色深浅。

### 7d. 极淡墨下划线 + 重墨字色 —— 最常用

> **本风格的标志性标记**。下划线几乎隐形（`#D6D6D6`），但被标记的文字升至重墨色（`#333333`），形成「墨色提亮」效果。

```html
<span style="border-bottom: 1.5px solid #D6D6D6;font-weight: 500;color: #333333;"><span leaf="">下划线标记的关键词</span></span>
```

### 7e. 极浅暖灰荧光笔效果

```html
<span style="background: linear-gradient(180deg, transparent 60%, #E8E5E0 60%);font-weight: 600;color: #333333;"><span leaf="">荧光笔效果长句</span></span>
```

---

## 组件 8 引用块（4 种变体）

### 8a. 墨底反白引用块（核心金句，视觉冲击最强）

> **本主题独有**。焦墨底 + 反白衬线大字。如一块墨砚横亘文间，气势磅礴。仅用于文章最核心的 1~2 句金句。

```html
<section style="margin: 48px 0;padding: 48px 32px;background: #0D0D0D;text-align: center;">
  <p style="font-family: 'Noto Serif SC', 'Source Han Serif SC', Georgia, serif;font-size: 18px;font-weight: 600;color: #F0EFEB;margin: 0;line-height: 2.0;letter-spacing: 1.2px;">
    <span leaf="">「核心金句占位，墨底反白如夜空悬月，字字沉静。」</span>
  </p>
</section>
```

### 8b. 浓淡双线居中引用（次核心金句）

> 上方 2px 浓墨线、下方 1px 极淡墨线，衬线字体居中。浓入淡出的经典水墨手法。

```html
<section style="margin: 48px 24px;padding: 40px 20px;border-top: 2px solid #1A1A1A;border-bottom: 1px solid #D6D6D6;text-align: center;background: #FAF9F6;">
  <p style="font-family: 'Noto Serif SC', 'Source Han Serif SC', Georgia, serif;font-size: 17px;font-weight: 600;color: #1A1A1A;margin: 0;line-height: 2.0;letter-spacing: 1px;">
    <span leaf="">「次核心金句占位，浓淡双线间意境自现。」</span>
  </p>
</section>
```

### 8c. 浓墨左竖条引用（旁注/补充）

> 左侧 2px 浓墨竖线，无底色。

```html
<section style="border-left: 2px solid #1A1A1A;padding: 12px 20px;margin: 0 24px 36px;background: #FAF9F6;">
  <p style="font-size: 14px;color: #6B6B6B;margin: 0;line-height: 2.1;text-align: justify;">
    <span leaf="">旁注或补充说明占位。</span>
  </p>
</section>
```

### 8d. 清墨轻量旁注（最轻，如毛笔蘸水写下的痕迹）

```html
<section style="border-left: 1px solid #D6D6D6;padding: 8px 16px;margin: 0 24px 32px;">
  <p style="font-size: 13px;color: #A0A0A0;margin: 0;line-height: 2.0;text-align: justify;">
    <span leaf="">极轻量旁注占位，清墨之色，几不可察。</span>
  </p>
</section>
```

---

## 组件 9 提示块（墨渐变左边 + 古雅小标签）

> 左侧 3px 渐变竖条（浓墨→淡墨），模拟毛笔竖划的起收笔变化。

```html
<section style="margin: 0 24px 40px;padding: 20px 20px;border-left: 3px solid #1A1A1A;border-image: linear-gradient(180deg, #1A1A1A, #D6D6D6) 1;">
  <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 10px;color: #333333;font-weight: 600;letter-spacing: 4px;margin: 0 0 10px;">
    <span leaf="">按    语</span>
  </p>
  <p style="font-size: 14px;color: #6B6B6B;margin: 0;line-height: 2.1;">
    <span leaf="">重要提示或核心结论占位。</span>
  </p>
</section>
```

---

## 组件 10 图片容器（美术馆展签风格）

> 图片无边框（让图片自己说话），下方说明文字用美术馆展签排版：左对齐、小字、清墨色、宽字间距。

```html
<section style="margin: 0 24px 10px;">
  <section style="margin: 0;overflow: hidden;">
    <span leaf=""><img src="图片URL" style="max-width: 100%;display: block;"></span>
  </section>
</section>
```

图片 + 美术馆展签式说明：

```html
<section style="margin: 0 24px 8px;">
  <section style="margin: 0;overflow: hidden;">
    <span leaf=""><img src="图片URL" style="max-width: 100%;display: block;"></span>
  </section>
</section>
<p style="font-size: 11px;color: #A0A0A0;text-align: left;margin: 10px 24px 40px;letter-spacing: 1.5px;line-height: 1.6;">
  <span leaf="">图说占位 / 作品名占位 / 尺寸材质占位</span>
</p>
```

---

## 组件 11 加粗结论段落

```html
<p style="margin-bottom: 32px;font-size: 15px;line-height: 2.1;text-align: justify;font-weight: 600;color: #1A1A1A;padding: 0 24px;letter-spacing: 0.6px;">
  <span leaf="">浓墨结论句占位，字重提至最深墨色。</span>
</p>
```

结合荧光笔变体：

```html
<p style="margin-bottom: 32px;font-size: 15px;line-height: 2.1;text-align: justify;font-weight: 600;color: #1A1A1A;padding: 0 24px;letter-spacing: 0.6px;">
  <span style="background: linear-gradient(180deg, transparent 60%, #E8E5E0 60%);"><span leaf="">暖灰荧光笔结论句占位。</span></span>
</p>
```

---

## 组件 12 数据/要点卡片组

### 两列版（极简墨线分隔，衬线超大数字）

```html
<section style="display: flex;margin: 0 24px 40px;">
  <section style="flex: 1;padding: 32px 16px;text-align: center;border-right: 1px solid #D6D6D6;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 40px;font-weight: 700;color: #1A1A1A;margin: 0 0 8px;line-height: 1;letter-spacing: 1px;"><span leaf="">壹佰</span></p>
    <p style="font-size: 11px;color: #A0A0A0;margin: 0;letter-spacing: 2px;"><span leaf="">数据说明占位</span></p>
  </section>
  <section style="flex: 1;padding: 32px 16px;text-align: center;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 40px;font-weight: 700;color: #1A1A1A;margin: 0 0 8px;line-height: 1;letter-spacing: 1px;"><span leaf="">叁步</span></p>
    <p style="font-size: 11px;color: #A0A0A0;margin: 0;letter-spacing: 2px;"><span leaf="">数据说明占位</span></p>
  </section>
</section>
```

### 三列版（更密集的数据展示）

```html
<section style="display: flex;margin: 0 24px 40px;">
  <section style="flex: 1;padding: 24px 8px;text-align: center;border-right: 1px solid #D6D6D6;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 28px;font-weight: 700;color: #1A1A1A;margin: 0 0 6px;line-height: 1;"><span leaf="">97%</span></p>
    <p style="font-size: 10px;color: #A0A0A0;margin: 0;letter-spacing: 1px;"><span leaf="">数据标签</span></p>
  </section>
  <section style="flex: 1;padding: 24px 8px;text-align: center;border-right: 1px solid #D6D6D6;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 28px;font-weight: 700;color: #1A1A1A;margin: 0 0 6px;line-height: 1;"><span leaf="">5.2M</span></p>
    <p style="font-size: 10px;color: #A0A0A0;margin: 0;letter-spacing: 1px;"><span leaf="">数据标签</span></p>
  </section>
  <section style="flex: 1;padding: 24px 8px;text-align: center;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 28px;font-weight: 700;color: #1A1A1A;margin: 0 0 6px;line-height: 1;"><span leaf="">24h</span></p>
    <p style="font-size: 10px;color: #A0A0A0;margin: 0;letter-spacing: 1px;"><span leaf="">数据标签</span></p>
  </section>
</section>
```

### 要点列表版（大留白 + 浓墨编号 + 极淡线分隔）

```html
<section style="margin: 0 24px 40px;">
  <section style="display: flex;align-items: flex-start;padding: 24px 0;border-bottom: 1px solid #D6D6D6;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 20px;color: #1A1A1A;font-weight: 700;margin: 0;min-width: 36px;letter-spacing: 1px;"><span leaf="">壹</span></p>
    <p style="font-size: 14px;color: #6B6B6B;margin: 0;line-height: 2.0;padding-left: 12px;flex: 1;"><span leaf="">要点占位内容</span></p>
  </section>
  <section style="display: flex;align-items: flex-start;padding: 24px 0;border-bottom: 1px solid #D6D6D6;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 20px;color: #1A1A1A;font-weight: 700;margin: 0;min-width: 36px;letter-spacing: 1px;"><span leaf="">贰</span></p>
    <p style="font-size: 14px;color: #6B6B6B;margin: 0;line-height: 2.0;padding-left: 12px;flex: 1;"><span leaf="">要点占位内容</span></p>
  </section>
  <section style="display: flex;align-items: flex-start;padding: 24px 0;border-bottom: 1px solid #D6D6D6;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 20px;color: #1A1A1A;font-weight: 700;margin: 0;min-width: 36px;letter-spacing: 1px;"><span leaf="">叁</span></p>
    <p style="font-size: 14px;color: #6B6B6B;margin: 0;line-height: 2.0;padding-left: 12px;flex: 1;"><span leaf="">要点占位内容</span></p>
  </section>
</section>
```

---

## 组件 13 标签胶囊

### 墨痕灰底浓墨字（默认）

```html
<span style="display: inline-block;background: #E8E5E0;color: #1A1A1A;font-size: 11px;font-weight: 600;padding: 3px 12px;border-radius: 0;margin-right: 6px;letter-spacing: 1px;"><span leaf="">标签名</span></span>
```

### 极淡墨描边（轻量）

```html
<span style="display: inline-block;border: 1px solid #D6D6D6;color: #6B6B6B;font-size: 11px;font-weight: 500;padding: 3px 12px;border-radius: 0;margin-right: 6px;letter-spacing: 1px;"><span leaf="">标签名</span></span>
```

---

## 组件 14 END 结尾（墨底反白小块 + 金铜「完」）

> 呼应开篇墨底大卡，以一枚小墨底方块收尾。金铜色「完」字是全篇最后的暖色。

```html
<section style="padding: 0 24px;">
  <section style="text-align: center;margin: 64px 0 48px;">
    <section style="display: flex;align-items: center;justify-content: center;">
      <span style="height: 1px;width: 56px;background: linear-gradient(90deg, transparent, #D6D6D6);margin-right: 20px;"></span>
      <span style="display: inline-block;width: 32px;height: 32px;background: #0D0D0D;text-align: center;line-height: 32px;font-family: 'Noto Serif SC', Georgia, serif;font-size: 12px;color: #A8885A;font-weight: 600;letter-spacing: 1px;"><span leaf="">完</span></span>
      <span style="height: 1px;width: 56px;background: linear-gradient(90deg, #D6D6D6, transparent);margin-left: 20px;"></span>
    </section>
  </section>
</section>
```

---

## 组件 15 尾部作者签名区

```html
<section style="padding: 0 24px 56px;">
  <p style="margin-bottom: 32px;font-size: 15px;line-height: 2.1;text-align: justify;color: #6B6B6B;letter-spacing: 0.6px;">
    <span leaf="">我是 {{作者名}}，{{一句话简介占位}}。</span>
  </p>
  <p style="margin-bottom: 32px;font-size: 15px;line-height: 2.1;text-align: justify;color: #6B6B6B;letter-spacing: 0.6px;">
    <span leaf="">如果你觉得今天这篇有收获，欢迎</span>
    <strong style="color: #1A1A1A;"><span leaf="">点赞、在看、转发</span></strong>
    <span leaf="">三连，我们下篇见。</span>
  </p>
</section>
```

---

## 组件 16 墨底反白小卡片（文中重点结论）

> 非全宽，左右有 margin。用于章节中的核心结论短句（与开篇大卡和 END 呼应，但更紧凑）。全篇 ≤3 处。

```html
<section style="margin: 32px 24px 40px;padding: 28px 24px;background: #0D0D0D;text-align: center;">
  <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 15px;color: #F0EFEB;margin: 0;line-height: 1.9;letter-spacing: 1px;font-weight: 500;">
    <span leaf="">核心结论短句占位，墨底反白强调。</span>
  </p>
</section>
```

---

## 组件 17 步骤编号标签

```html
<section style="display: flex;align-items: flex-start;margin: 0 24px 28px;">
  <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 24px;color: #E8E5E0;font-weight: 700;margin: 0;min-width: 40px;line-height: 1;padding-top: 4px;letter-spacing: 1px;"><span leaf="">壹</span></p>
  <section style="flex: 1;padding-left: 12px;">
    <p style="font-size: 15px;color: #333333;margin: 0 0 8px;font-weight: 600;line-height: 1.8;"><span leaf="">步骤标题占位</span></p>
    <p style="font-size: 14px;color: #6B6B6B;margin: 0;line-height: 2.1;"><span leaf="">步骤说明占位。</span></p>
  </section>
</section>
```

---

## 组件 18 代码块（墨痕底 + 浓墨左线）

```html
<section style="margin: 0 24px 36px;padding: 20px;background: #E8E5E0;border-left: 2px solid #1A1A1A;">
  <p style="font-family: 'Menlo', 'Monaco', 'Courier New', monospace;font-size: 13px;color: #333333;margin: 0;line-height: 1.8;word-break: break-all;">
    <span leaf="">代码内容占位</span>
  </p>
</section>
```

---

## 组件 19 行内代码

```html
<span style="background: #E8E5E0;color: #333333;padding: 2px 6px;border-radius: 0;font-family: 'Menlo', 'Monaco', 'Courier New', monospace;font-size: 13px;"><span leaf="">code</span></span>
```

---

## 组件 20 无序列表

```html
<section style="padding: 0 24px;margin-bottom: 32px;">
  <section style="display: flex;align-items: flex-start;margin-bottom: 14px;">
    <span style="color: #D6D6D6;margin-right: 12px;font-size: 6px;line-height: 2.1;padding-top: 8px;"><span leaf="">●</span></span>
    <p style="font-size: 15px;color: #6B6B6B;margin: 0;line-height: 2.1;flex: 1;"><span leaf="">列表项占位</span></p>
  </section>
  <section style="display: flex;align-items: flex-start;margin-bottom: 14px;">
    <span style="color: #D6D6D6;margin-right: 12px;font-size: 6px;line-height: 2.1;padding-top: 8px;"><span leaf="">●</span></span>
    <p style="font-size: 15px;color: #6B6B6B;margin: 0;line-height: 2.1;flex: 1;"><span leaf="">列表项占位</span></p>
  </section>
</section>
```

---

## 组件 21 有序列表

```html
<section style="padding: 0 24px;margin-bottom: 32px;">
  <section style="display: flex;align-items: flex-start;margin-bottom: 14px;">
    <span style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 13px;color: #1A1A1A;font-weight: 600;margin-right: 12px;min-width: 24px;letter-spacing: 0.5px;"><span leaf="">一、</span></span>
    <p style="font-size: 15px;color: #6B6B6B;margin: 0;line-height: 2.1;flex: 1;"><span leaf="">列表项占位</span></p>
  </section>
  <section style="display: flex;align-items: flex-start;margin-bottom: 14px;">
    <span style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 13px;color: #1A1A1A;font-weight: 600;margin-right: 12px;min-width: 24px;letter-spacing: 0.5px;"><span leaf="">二、</span></span>
    <p style="font-size: 15px;color: #6B6B6B;margin: 0;line-height: 2.1;flex: 1;"><span leaf="">列表项占位</span></p>
  </section>
</section>
```

---

## 组件 22 对比卡片（墨色对比 —— 一侧墨底一侧素宣）

> **本主题独有**：左栏墨底反白、右栏素宣正色，形成最直观的视觉对比。

```html
<section style="display: flex;margin: 0 24px 40px;">
  <section style="flex: 1;background: #0D0D0D;padding: 24px 16px;">
    <p style="font-size: 11px;color: #A0A0A0;margin: 0 0 8px;letter-spacing: 3px;"><span leaf="">正</span></p>
    <p style="font-size: 14px;color: #F0EFEB;margin: 0;line-height: 1.9;"><span leaf="">正面观点占位</span></p>
  </section>
  <section style="flex: 1;background: #FAF9F6;padding: 24px 16px;border: 1px solid #D6D6D6;border-left: none;">
    <p style="font-size: 11px;color: #A0A0A0;margin: 0 0 8px;letter-spacing: 3px;"><span leaf="">反</span></p>
    <p style="font-size: 14px;color: #6B6B6B;margin: 0;line-height: 1.9;"><span leaf="">反面观点占位</span></p>
  </section>
</section>
```

---

## 组件 23 FAQ 问答区

```html
<section style="margin: 0 24px 32px;border-bottom: 1px solid #D6D6D6;padding-bottom: 24px;">
  <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 15px;color: #1A1A1A;font-weight: 600;margin: 0 0 12px;line-height: 1.9;letter-spacing: 0.5px;">
    <span leaf="">问：问题占位？</span>
  </p>
  <p style="font-size: 14px;color: #6B6B6B;margin: 0;line-height: 2.1;">
    <span leaf="">答：回答占位。</span>
  </p>
</section>
```

---

## 组件 24 CTA 行动呼吁（墨底反白号召）

```html
<section style="margin: 40px 24px;padding: 32px 24px;background: #0D0D0D;text-align: center;">
  <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 16px;color: #F0EFEB;font-weight: 600;margin: 0 0 8px;letter-spacing: 1px;">
    <span leaf="">行动呼吁标题占位</span>
  </p>
  <p style="font-size: 12px;color: #A0A0A0;margin: 0;letter-spacing: 1px;">
    <span leaf="">补充说明占位</span>
  </p>
</section>
```

---

## 组件 25 墨渐变装饰分隔（纯装饰，可选）

> 从焦墨到透明的超短渐变线，居中放置，如一笔飞白。

```html
<section style="text-align: center;margin: 56px 0;">
  <span style="display: inline-block;width: 48px;height: 2px;background: linear-gradient(90deg, #0D0D0D, transparent);"></span>
</section>
```

---

## 组件 26 全宽墨底区块（章节级别的墨底段落）

> 偶尔用于某个关键段落需要脱离常规节奏时，整段变为墨底反白。全篇 ≤2 处。

```html
<section style="margin: 40px 0;padding: 40px 32px;background: #0D0D0D;">
  <p style="font-size: 15px;line-height: 2.1;text-align: justify;color: #F0EFEB;letter-spacing: 0.6px;">
    <span leaf="">这一整段的正文内容都在墨底上呈现，反白字如月光。用于文章中需要特别脱出、独立成段的核心论述。</span>
  </p>
</section>
```

---

## 完整文章模板骨架

```html
<section style="max-width: 677px;margin: 0 auto;background: #FAF9F6;font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;color: #6B6B6B;line-height: 2.1;letter-spacing: 0.6px;overflow-x: hidden;">

  <!-- 1. 开篇墨底反白大卡（标志性组件） -->
  <!-- 组件 2 -->

  <!-- 2. 前言正文（开场白） -->
  <section style="padding: 0 0 24px;">
    <!-- 组件 6 正文段落 × N -->
  </section>

  <!-- 3. 目录导读 -->
  <!-- 组件 3 三栏竖线分隔 -->

  <!-- 4. 章节分割线 -->
  <!-- 组件 4 墨渐变横扫线 -->

  <!-- 5. 第一章 -->
  <!-- 组件 5（48px 水印壹 + 24px 衬线标题 + 短墨线） -->
  <!--   正文 6 + 高亮 7 + 引用 8 + 提示 9 + 图片 10 + 数据 12 -->
  <!--   可选：墨底反白引用 8a / 墨底小卡 16 / 全宽墨底段 26 -->

  <!-- 6. 章节分割线 -->

  <!-- 7. 第二章 -->
  <!-- 组件 5（贰） -->

  <!-- ... 更多章节 ... -->

  <!-- 8. 章节分割线 -->

  <!-- 9. 结语 -->
  <!-- 组件 5（∞ 变体） -->

  <!-- 10. 结尾 -->
  <!-- 组件 14（墨底方块 + 金铜「完」） -->

  <!-- 11. 签名 -->
  <!-- 组件 15 -->

</section>
```

---

## 视觉层级设计 —— 墨分五色 × 3 层

| 层级 | 墨色 | 用途 | 频率 |
|------|------|------|------|
| **焦墨层** | `#0D0D0D` 墨底反白 | 开篇大卡、核心金句引用 8a、END 方块、墨底小卡 16、全宽墨底段 26 | 全文 ≤6 处墨底元素 |
| **浓墨层** | `#1A1A1A` 浓墨 | 大标题、核心加粗、竖条引用线 | 结构性使用 |
| **标记层** | `#D6D6D6` 极淡线 + `#333333` 重墨字 | 正文关键词标记 | 每段 1~2 处 |

**克制原则**：
- **墨底反白**是本主题最强视觉武器——开篇必用（组件 2），核心金句可用（8a），章节内偶尔用（16/26），但全篇墨底元素总数 ≤6 个
- **金铜色**（`#A8885A`）全文仅 2 处：开篇署名 + END 落款，绝不用于正文
- 正文用**淡墨**（`#6B6B6B`）而非深黑——让文字在宣纸上「浮」着，不压迫读者
- 章节留白 96px+，比所有其他主题都大——呼吸感即高级感
- 所有圆角 = 0（`border-radius: 0`）——方正锐利是墨·境的性格
- 标签胶囊无圆角——与方正气质一致

---

## 文章类型 → 组件组合配方

| 文章类型 | 核心组件组合 | 点缀组件 |
|---|---|---|
| 深度随笔/文化评论（最佳场景） | 正文 6 + 墨底反白引用 8a + 加粗结论 11 | 清墨旁注 8d |
| 艺术鉴赏/展览评介 | 正文 6 + 图片(展签) 10 + 双线引用 8b | 墨底小卡 16 |
| 读书笔记/知识札记 | 正文 6 + 要点列表 12 + 墨痕标签 7b | 提示块 9 |
| 观点分析/社评 | 正文 6 + 墨底反白对比 22 + 加粗结论 11 | 全宽墨底段 26 |
| 访谈/人物记 | 正文 6 + 竖条引用 8c + 墨底引用 8a | 清墨旁注 8d |
| 教程指南（弱契合） | 正文 6 + 步骤编号 17 + 代码块 18 | 提示块 9 |

所有类型共用固定结构：开篇墨底大卡 2 + 目录 3 + 章节标题 5 + 分割线 4 + END 14 + 签名 15。

---

## Markdown → 墨·境排版映射规则

| Markdown 元素 | 对应组件 | 说明 |
|---|---|---|
| `# 标题` | 不使用 | 公众号文章标题在平台设置 |
| `> 引言金句` | 组件 2 墨底反白大卡 | 焦墨底 + 反白衬线大字 + 金铜署名 |
| `## 章节标题` | 组件 5 章节标题 | 48px 水印编号 + 24px 衬线标题 + 短墨线，结语用 ∞ |
| 普通段落 | 组件 6 正文段落 | 淡墨色，2.1 行高，标记关键词 |
| `**加粗文字**` | 组件 7a 重墨加粗（默认）或浓墨加粗（锚点） | 重墨为主 |
| `==高亮文字==` | 组件 7b 墨痕灰底浓墨字标签 | 核心概念 |
| `<u>下划线</u>` | 组件 7d 极淡墨下划线 + 重墨字 | 1.5px `#D6D6D6` + color `#333333` |
| `~~荧光笔~~` | 组件 7e 极浅暖灰荧光笔 | 偶尔用 |
| `> 引用段落`（核心金句） | 组件 8a 墨底反白引用 | 最强视觉焦点 |
| `> 引用段落`（金句） | 组件 8b 浓淡双线引用 | 次核心金句 |
| `> 引用段落`（旁注） | 组件 8c 浓墨竖条引用 | 补充说明 |
| 极轻量旁注 | 组件 8d 清墨旁注 | 最轻 |
| `!> 提示文字` | 组件 9 提示块 | 渐变竖条 +「按语」 |
| `![](图片)` | 组件 10 图片容器 | 无边框 + 展签说明 |
| 数据展示 | 组件 12 数据卡片组 | 竖线分隔 + 衬线超大数字 |
| 要点列表 | 组件 12 要点列表版 | 浓墨编号 + 极淡线分隔 |
| 行内标签 | 组件 13 标签胶囊 | 墨痕灰底无圆角 |
| `---` | 组件 4 章节分割线 | 墨渐变横扫线 + 96px 留白 |
| 文末 | 组件 14 + 15 | 墨底方块金铜「完」+ 签名 |
| 核心段（可选） | 组件 16 或 26 | 墨底反白小卡或全宽墨底段 |
