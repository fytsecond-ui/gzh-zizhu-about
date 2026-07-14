# 公众号排版组件库 —— 国美·水墨清韵（Ink Elegance）

> **使用说明**：本组件库为「国美·水墨清韵」主题，所有组件使用**内联样式**，可直接复制粘贴到微信公众号编辑器。
>
> **设计风格**：取法中国美术学院水墨传统，以墨色浓淡五色（焦浓重淡清）为基底，极致留白 + 衬线宋体大字 + 墨色渐变细线 + 印章点缀。通篇只见黑白灰，偶尔一抹朱砂红作印章式点睛。呼吸感极强，书卷气浓郁。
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

## 设计变量速查表

```
主色调（浓墨）：    #1A1A1A（标题/核心强调，墨色最深）
正文色（重墨）：    #3D3D3D（正文主色，沉稳不刺眼）
辅助文字色（淡墨）：#9E9E9E（署名/说明/旁注）
细线色（清墨）：    #D9D9D9（1px 分隔线）
底色：              #FAFAF8（微暖白，宣纸质感）
印章朱砂红：        #C23B22（全篇仅 1~2 处，印章式点缀）
下划线标记色：      #B8B0A8（温暖浅灰褐，正文关键词专用）
荧光笔色：          #E8E4DE（极浅暖灰，底部半高亮，偶尔用）
标签底色：          #F0EDE8（极浅暖灰底，胶囊标签用）
标签文字色：        #4A4540（深暖灰，胶囊标签文字）

正文字号：          15px
行高：              2.0
字间距：            0.5px
段落间距：          28px+
章节上下留白：      72px+
内容区边距：        0 20px（左右各 20px，宽绰如宣纸留边）

标题字体：          'Noto Serif SC', 'Source Han Serif SC', Georgia, 'Times New Roman', serif（宋体衬线）
正文字体：          -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif
```

---

## 组件 1 全局容器

```html
<section style="max-width: 677px;margin: 0 auto;background: #FAFAF8;font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;color: #3D3D3D;line-height: 2.0;letter-spacing: 0.5px;overflow-x: hidden;">

  <!-- 所有组件放在这里 -->

</section>
```

---

## 组件 2 开头引言卡片（宣纸留白 + 衬线竖排感大字 + 墨线框）

> 微暖白底，上方一条 2px 墨色线（`#1A1A1A`），下方一条 1px 淡墨线（`#D9D9D9`），形成"浓入淡出"的墨色层次。衬线字体大字金句居中，右下署名小字。

```html
<section style="margin: 40px 20px 56px;padding: 48px 28px;border-top: 2px solid #1A1A1A;border-bottom: 1px solid #D9D9D9;text-align: center;background: #FAFAF8;">
  <p style="font-family: 'Noto Serif SC', 'Source Han Serif SC', Georgia, 'Times New Roman', serif;font-size: 20px;font-weight: 600;color: #1A1A1A;margin: 0 0 32px;line-height: 1.9;letter-spacing: 1.2px;">
    <span leaf="">墨分五色，意在笔先。</span><br><span leaf="">留白处，自有山水。</span>
  </p>
  <p style="font-size: 12px;color: #9E9E9E;margin: 0;letter-spacing: 2px;">
    <span leaf="">—— 署名占位</span>
  </p>
</section>
```

**效果**：上浓下淡的墨线框定空间，宋体大字在宣纸色底上极具书法质感。

---

## 组件 3 前言导读区域（水墨目录）

> 三列等宽，用竖线（|）分隔的极简目录。编号用浓墨衬线数字，说明用正文色。上下各一条淡墨细线。

```html
<section style="padding: 0 20px 56px;">
  <p style="font-size: 10px;color: #9E9E9E;margin: 0 0 20px;letter-spacing: 3px;">
    <span leaf="">目 · 录</span>
  </p>
  <section style="border-top: 1px solid #D9D9D9;">
    <section style="display: flex;">
      <section style="flex: 1;padding: 20px 12px 20px 0;border-bottom: 1px solid #D9D9D9;border-right: 1px solid #D9D9D9;margin-right: 16px;">
        <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 18px;color: #1A1A1A;font-weight: 700;margin: 0 0 6px;line-height: 1;"><span leaf="">壹</span></p>
        <p style="font-size: 13px;color: #3D3D3D;margin: 0;line-height: 1.5;"><span leaf="">第一个章节要点</span></p>
      </section>
      <section style="flex: 1;padding: 20px 12px 20px 0;border-bottom: 1px solid #D9D9D9;border-right: 1px solid #D9D9D9;margin-right: 16px;">
        <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 18px;color: #1A1A1A;font-weight: 700;margin: 0 0 6px;line-height: 1;"><span leaf="">贰</span></p>
        <p style="font-size: 13px;color: #3D3D3D;margin: 0;line-height: 1.5;"><span leaf="">第二个章节要点</span></p>
      </section>
      <section style="flex: 1;padding: 20px 0 20px 0;border-bottom: 1px solid #D9D9D9;">
        <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 18px;color: #1A1A1A;font-weight: 700;margin: 0 0 6px;line-height: 1;"><span leaf="">叁</span></p>
        <p style="font-size: 13px;color: #3D3D3D;margin: 0;line-height: 1.5;"><span leaf="">第三个章节要点</span></p>
      </section>
    </section>
  </section>
</section>
```

---

## 组件 4 章节分割线（墨色渐隐线，超大留白）

> 从左侧浓墨渐变至右侧透明，模拟毛笔横扫纸面的行笔感。上下各 72px 留白。

```html
<section style="padding: 0 20px;">
  <section style="height: 1px;background: linear-gradient(90deg, #1A1A1A 0%, #D9D9D9 60%, transparent 100%);margin: 72px 0 0;">
    <span leaf=""><br></span>
  </section>
</section>
```

---

## 组件 5 章节标题组件（大写汉字数字 + 衬线标题 + 墨色短横线）

> 用中文大写数字（壹贰叁）替代阿拉伯数字，衬线中文大标题，标题下方一条短墨线（32px 宽，浓墨）。

```html
<section style="margin-top: 72px;margin-bottom: 36px;padding: 0 20px;">
  <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 12px;color: #9E9E9E;font-weight: 400;letter-spacing: 3px;margin: 0 0 12px;">
    <span leaf="">壹</span>
  </p>
  <h3 style="font-family: 'Noto Serif SC', 'Source Han Serif SC', Georgia, 'Times New Roman', serif;font-size: 22px;font-weight: 700;color: #1A1A1A;margin: 0 0 16px;letter-spacing: 1px;line-height: 1.5;">
    <span leaf="">章节标题占位</span>
  </h3>
  <section style="width: 32px;height: 2px;background: #1A1A1A;">
    <span leaf=""><br></span>
  </section>

  <!-- 本章节正文内容放在这里 -->

</section>
```

**结语章节变体**（编号用「末」，呼应水墨收笔之意）：

```html
<p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 12px;color: #9E9E9E;font-weight: 400;letter-spacing: 3px;margin: 0 0 12px;">
  <span leaf="">末</span>
</p>
```

---

## 组件 6 正文段落

> **关键规则**：每个正文段落中，应主动识别 1~2 个**关键语句或关键词**，用**温暖浅褐下划线（7d）**进行标记。这是水墨主题的核心视觉特征——在极简中锚定每段精华。

**基础段落**：

```html
<p style="margin-bottom: 28px;font-size: 15px;line-height: 2.0;text-align: justify;color: #3D3D3D;padding: 0 20px;letter-spacing: 0.5px;">
  <span leaf="">正文内容，15px 字号，2.0 倍行高，两端对齐。段落间距 28px，字间距 0.5px，行间留白充裕如宣纸上的墨迹。</span>
</p>
```

**带关键词下划线标记的段落**（推荐默认使用）：

```html
<p style="margin-bottom: 28px;font-size: 15px;line-height: 2.0;text-align: justify;color: #3D3D3D;padding: 0 20px;letter-spacing: 0.5px;">
  <span leaf="">正文内容的前半部分，引出核心概念，</span>
  <span style="border-bottom: 1.5px solid #B8B0A8;font-weight: 500;"><span leaf="">这是需要强调的关键语句</span></span>
  <span leaf="">，后半部分继续阐述。</span>
</p>
```

**标记原则**：
- 每段选 1~2 个关键短语加下划线，克制使用
- 优先标记：核心观点、结论性判断、关键数据
- 下划线色为温暖浅褐 `#B8B0A8`，如淡墨痕迹

---

## 组件 7 正文高亮样式（4 种变体 + 使用策略）

> **核心设计理念**：水墨只分浓淡，不见杂色。除印章朱砂红（全篇 ≤2 处）外，一切强调只用灰度深浅变化。
>
> **使用优先级**：
> 1. **7d 温暖浅褐下划线** —— 正文默认标记方式
> 2. **7a 加粗（浓墨/重墨）** —— 加粗为主，浓墨仅限锚点
> 3. **7b 暖灰底深字标签** —— 核心概念标签（每篇 2~3 个）
> 4. **7e 极浅暖灰荧光笔** —— 偶尔用于长句强调

### 7a. 加粗强调

普通加粗（默认）：
```html
<strong style="color: #1A1A1A;"><span leaf="">普通加粗强调</span></strong>
```

浓墨加粗（仅限关键锚点，全文 ≤5 处）：
```html
<strong style="color: #1A1A1A;font-weight: 700;"><span leaf="">浓墨加粗，仅用于核心概念首次出现</span></strong>
```

### 7b. 暖灰底深字标签

> 极浅暖灰底 + 深暖灰字，如宣纸上的淡墨印记。

```html
<span style="background: #F0EDE8;color: #4A4540;padding: 2px 8px;border-radius: 1px;font-weight: 600;font-size: 14px;"><span leaf="">关键词标签</span></span>
```

### 7c. 留空（本风格不设此变体，保持水墨纯粹）

> 水墨主题不设彩色背景高亮——色块与墨韵气质相悖。

### 7d. 温暖浅褐下划线 —— 最常用

> **本风格的标志性标记方式**。颜色为温暖浅褐 `#B8B0A8`，如淡墨在宣纸上晕开的痕迹。

```html
<span style="border-bottom: 1.5px solid #B8B0A8;font-weight: 500;"><span leaf="">下划线标记的关键词</span></span>
```

### 7e. 极浅暖灰荧光笔效果

```html
<span style="background: linear-gradient(180deg, transparent 60%, #E8E4DE 60%);font-weight: 600;color: #1A1A1A;"><span leaf="">荧光笔效果的重要长句</span></span>
```

---

## 组件 8 引用块（3 种变体）

### 8a. 居中衬线大字引用（核心金句，水墨意境最浓）

> 宣纸底，上方 2px 浓墨线、下方 1px 淡墨线，衬线字体居中。浓入淡出，如一幅立轴。

```html
<section style="margin: 48px 20px;padding: 40px 24px;border-top: 2px solid #1A1A1A;border-bottom: 1px solid #D9D9D9;text-align: center;background: #FAFAF8;">
  <p style="font-family: 'Noto Serif SC', 'Source Han Serif SC', Georgia, serif;font-size: 18px;font-weight: 600;color: #1A1A1A;margin: 0;line-height: 2.0;letter-spacing: 1px;">
    <span leaf="">「核心金句占位，衬线宋体自带书卷气，墨色浓淡间意境自现。」</span>
  </p>
</section>
```

### 8b. 左竖条引用（墨色竖笔，如行书竖划）

> 左侧 2px 浓墨竖线，无底色，模拟毛笔竖划起笔。

```html
<section style="border-left: 2px solid #1A1A1A;padding: 12px 20px;margin: 0 20px 32px;background: #FAFAF8;">
  <p style="font-size: 14px;color: #3D3D3D;margin: 0;line-height: 2.0;text-align: justify;">
    <span leaf="">旁注或补充说明，左侧墨色竖线如一笔竖划，定下节奏。</span>
  </p>
</section>
```

### 8c. 淡墨旁注（最轻量）

> 仅左侧 1px 淡墨线，字号小，颜色浅，如毛笔蘸淡墨写下的小注。

```html
<section style="border-left: 1px solid #D9D9D9;padding: 8px 16px;margin: 0 20px 28px;">
  <p style="font-size: 13px;color: #9E9E9E;margin: 0;line-height: 1.9;text-align: justify;">
    <span leaf="">淡墨旁注，几乎不打扰主文节奏。</span>
  </p>
</section>
```

---

## 组件 9 提示块（墨色竖条 + 篆体风小标签）

> 浓墨左竖条 + 小标签区分，保持水墨纯粹。

```html
<section style="margin: 0 20px 36px;padding: 18px 20px;border-left: 2px solid #1A1A1A;">
  <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 10px;color: #1A1A1A;font-weight: 600;letter-spacing: 3px;margin: 0 0 8px;">
    <span leaf="">按 · 语</span>
  </p>
  <p style="font-size: 14px;color: #3D3D3D;margin: 0;line-height: 2.0;">
    <span leaf="">重要提示或核心结论占位，以「按语」替代英文 NOTE，呼应书卷传统。</span>
  </p>
</section>
```

---

## 组件 10 图片容器

> 图片外框用 1px 淡墨线，模拟装裱画框的极简边线。

```html
<section style="margin: 0 20px 10px;border: 1px solid #D9D9D9;">
  <section style="margin: 0;overflow: hidden;">
    <span leaf=""><img src="图片URL" style="max-width: 100%;display: block;"></span>
  </section>
</section>
```

图片 + 说明文字：

```html
<section style="margin: 0 20px 8px;border: 1px solid #D9D9D9;">
  <section style="margin: 0;overflow: hidden;">
    <span leaf=""><img src="图片URL" style="max-width: 100%;display: block;"></span>
  </section>
</section>
<p style="font-size: 12px;color: #9E9E9E;text-align: center;margin: 8px 20px 36px;letter-spacing: 1px;">
  <span leaf="">— 图说占位</span>
</p>
```

---

## 组件 11 加粗结论段落

```html
<p style="margin-bottom: 28px;font-size: 15px;line-height: 2.0;text-align: justify;font-weight: 600;color: #1A1A1A;padding: 0 20px;letter-spacing: 0.5px;">
  <span leaf="">浓墨结论句，字重加深到墨色最浓处，靠墨色深浅传达分量。</span>
</p>
```

结合荧光笔的变体：

```html
<p style="margin-bottom: 28px;font-size: 15px;line-height: 2.0;text-align: justify;font-weight: 600;color: #1A1A1A;padding: 0 20px;letter-spacing: 0.5px;">
  <span style="background: linear-gradient(180deg, transparent 60%, #E8E4DE 60%);"><span leaf="">暖灰荧光笔标记的结论句。</span></span>
</p>
```

---

## 组件 12 数据/要点卡片组

### 两列版（细墨线边框，衬线大数字）

```html
<section style="display: flex;margin: 0 20px 36px;">
  <section style="flex: 1;border: 1px solid #D9D9D9;padding: 28px 16px;margin-right: 12px;text-align: center;background: #FAFAF8;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 36px;font-weight: 700;color: #1A1A1A;margin: 0 0 8px;line-height: 1;"><span leaf="">壹佰</span></p>
    <p style="font-size: 11px;color: #9E9E9E;margin: 0;letter-spacing: 1px;"><span leaf="">数据说明占位</span></p>
  </section>
  <section style="flex: 1;border: 1px solid #D9D9D9;padding: 28px 16px;text-align: center;background: #FAFAF8;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 36px;font-weight: 700;color: #1A1A1A;margin: 0 0 8px;line-height: 1;"><span leaf="">叁步</span></p>
    <p style="font-size: 11px;color: #9E9E9E;margin: 0;letter-spacing: 1px;"><span leaf="">数据说明占位</span></p>
  </section>
</section>
```

### 要点列表版（竖排，淡墨线分隔，中文大写编号）

```html
<section style="margin: 0 20px 36px;border-top: 1px solid #D9D9D9;">
  <section style="display: flex;align-items: baseline;padding: 18px 0;border-bottom: 1px solid #D9D9D9;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 14px;color: #1A1A1A;font-weight: 600;margin: 0;min-width: 28px;"><span leaf="">壹</span></p>
    <p style="font-size: 14px;color: #3D3D3D;margin: 0;line-height: 1.8;padding-left: 12px;"><span leaf="">要点占位：简明扼要的核心内容</span></p>
  </section>
  <section style="display: flex;align-items: baseline;padding: 18px 0;border-bottom: 1px solid #D9D9D9;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 14px;color: #1A1A1A;font-weight: 600;margin: 0;min-width: 28px;"><span leaf="">贰</span></p>
    <p style="font-size: 14px;color: #3D3D3D;margin: 0;line-height: 1.8;padding-left: 12px;"><span leaf="">要点占位：简明扼要的核心内容</span></p>
  </section>
  <section style="display: flex;align-items: baseline;padding: 18px 0;border-bottom: 1px solid #D9D9D9;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 14px;color: #1A1A1A;font-weight: 600;margin: 0;min-width: 28px;"><span leaf="">叁</span></p>
    <p style="font-size: 14px;color: #3D3D3D;margin: 0;line-height: 1.8;padding-left: 12px;"><span leaf="">要点占位：简明扼要的核心内容</span></p>
  </section>
</section>
```

---

## 组件 13 标签胶囊

### 暖灰底深字（默认）

```html
<span style="display: inline-block;background: #F0EDE8;color: #4A4540;font-size: 11px;font-weight: 600;padding: 2px 10px;border-radius: 1px;margin-right: 6px;letter-spacing: 0.5px;"><span leaf="">标签名</span></span>
```

### 淡墨描边（轻量）

```html
<span style="display: inline-block;border: 1px solid #D9D9D9;color: #3D3D3D;font-size: 11px;font-weight: 500;padding: 2px 10px;border-radius: 1px;margin-right: 6px;letter-spacing: 0.5px;"><span leaf="">标签名</span></span>
```

---

## 组件 14 END 结尾分割线（印章式收尾）

> 居中一枚小小的「完」字，左右各一条墨色渐隐线。朱砂红「完」字如落款印章，全篇唯一的色彩点缀。

```html
<section style="padding: 0 20px;">
  <section style="text-align: center;margin: 56px 0 44px;">
    <section style="display: flex;align-items: center;justify-content: center;">
      <span style="height: 1px;width: 48px;background: linear-gradient(90deg, transparent, #D9D9D9);margin-right: 16px;"></span>
      <span style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 12px;color: #C23B22;letter-spacing: 2px;font-weight: 600;"><span leaf="">完</span></span>
      <span style="height: 1px;width: 48px;background: linear-gradient(90deg, #D9D9D9, transparent);margin-left: 16px;"></span>
    </section>
  </section>
</section>
```

---

## 组件 15 尾部作者签名区

```html
<section style="padding: 0 20px 48px;">
  <p style="margin-bottom: 28px;font-size: 15px;line-height: 2.0;text-align: justify;color: #3D3D3D;letter-spacing: 0.5px;">
    <span leaf="">我是 {{作者名}}，{{一句话简介占位}}。</span>
  </p>
  <p style="margin-bottom: 28px;font-size: 15px;line-height: 2.0;text-align: justify;color: #3D3D3D;letter-spacing: 0.5px;">
    <span leaf="">如果你觉得今天这篇有收获，欢迎</span>
    <strong style="color: #1A1A1A;"><span leaf="">点赞、在看、转发</span></strong>
    <span leaf="">三连，我们下篇见。</span>
  </p>
</section>
```

---

## 组件 16 印章式强调标记（全篇 ≤2 处）

> 朱砂红方框小字，模拟中国传统印章。仅用于文章最核心的一两个概念或结论。

```html
<span style="display: inline-block;border: 1px solid #C23B22;color: #C23B22;font-size: 11px;font-weight: 600;padding: 1px 6px;letter-spacing: 1px;"><span leaf="">印章标记</span></span>
```

---

## 组件 17 步骤编号标签（用于教程类内容）

```html
<section style="display: flex;align-items: flex-start;margin: 0 20px 24px;">
  <span style="display: inline-block;font-family: 'Noto Serif SC', Georgia, serif;font-size: 20px;font-weight: 700;color: #1A1A1A;min-width: 36px;line-height: 1;padding-top: 2px;"><span leaf="">壹</span></span>
  <section style="flex: 1;padding-left: 12px;">
    <p style="font-size: 15px;color: #3D3D3D;margin: 0 0 8px;font-weight: 600;line-height: 1.8;"><span leaf="">步骤标题占位</span></p>
    <p style="font-size: 14px;color: #3D3D3D;margin: 0;line-height: 2.0;"><span leaf="">步骤详细说明占位。</span></p>
  </section>
</section>
```

---

## 组件 18 代码块（淡墨底）

> 极浅暖灰底，模拟古籍中的批注区域。

```html
<section style="margin: 0 20px 32px;padding: 20px;background: #F0EDE8;border-left: 2px solid #1A1A1A;">
  <p style="font-family: 'Menlo', 'Monaco', 'Courier New', monospace;font-size: 13px;color: #3D3D3D;margin: 0;line-height: 1.8;word-break: break-all;">
    <span leaf="">代码内容占位</span>
  </p>
</section>
```

---

## 组件 19 行内代码

```html
<span style="background: #F0EDE8;color: #3D3D3D;padding: 2px 6px;border-radius: 1px;font-family: 'Menlo', 'Monaco', 'Courier New', monospace;font-size: 13px;"><span leaf="">code</span></span>
```

---

## 组件 20 无序列表

```html
<section style="padding: 0 20px;margin-bottom: 28px;">
  <section style="display: flex;align-items: flex-start;margin-bottom: 12px;">
    <span style="color: #9E9E9E;margin-right: 10px;font-size: 8px;line-height: 2.0;padding-top: 6px;"><span leaf="">◆</span></span>
    <p style="font-size: 15px;color: #3D3D3D;margin: 0;line-height: 2.0;flex: 1;"><span leaf="">列表项占位内容</span></p>
  </section>
  <section style="display: flex;align-items: flex-start;margin-bottom: 12px;">
    <span style="color: #9E9E9E;margin-right: 10px;font-size: 8px;line-height: 2.0;padding-top: 6px;"><span leaf="">◆</span></span>
    <p style="font-size: 15px;color: #3D3D3D;margin: 0;line-height: 2.0;flex: 1;"><span leaf="">列表项占位内容</span></p>
  </section>
</section>
```

---

## 组件 21 有序列表

```html
<section style="padding: 0 20px;margin-bottom: 28px;">
  <section style="display: flex;align-items: flex-start;margin-bottom: 12px;">
    <span style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 13px;color: #1A1A1A;font-weight: 600;margin-right: 10px;min-width: 20px;"><span leaf="">一、</span></span>
    <p style="font-size: 15px;color: #3D3D3D;margin: 0;line-height: 2.0;flex: 1;"><span leaf="">列表项占位内容</span></p>
  </section>
  <section style="display: flex;align-items: flex-start;margin-bottom: 12px;">
    <span style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 13px;color: #1A1A1A;font-weight: 600;margin-right: 10px;min-width: 20px;"><span leaf="">二、</span></span>
    <p style="font-size: 15px;color: #3D3D3D;margin: 0;line-height: 2.0;flex: 1;"><span leaf="">列表项占位内容</span></p>
  </section>
</section>
```

---

## 组件 22 对比卡片（两栏墨线分隔）

```html
<section style="display: flex;margin: 0 20px 36px;border-top: 2px solid #1A1A1A;">
  <section style="flex: 1;padding: 20px 16px 20px 0;border-right: 1px solid #D9D9D9;border-bottom: 1px solid #D9D9D9;">
    <p style="font-size: 11px;color: #9E9E9E;margin: 0 0 8px;letter-spacing: 2px;"><span leaf="">正</span></p>
    <p style="font-size: 14px;color: #3D3D3D;margin: 0;line-height: 1.8;"><span leaf="">正面观点或做法占位</span></p>
  </section>
  <section style="flex: 1;padding: 20px 0 20px 16px;border-bottom: 1px solid #D9D9D9;">
    <p style="font-size: 11px;color: #9E9E9E;margin: 0 0 8px;letter-spacing: 2px;"><span leaf="">反</span></p>
    <p style="font-size: 14px;color: #3D3D3D;margin: 0;line-height: 1.8;"><span leaf="">反面观点或做法占位</span></p>
  </section>
</section>
```

---

## 组件 23 FAQ 问答区

```html
<section style="margin: 0 20px 28px;border-bottom: 1px solid #D9D9D9;padding-bottom: 20px;">
  <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 15px;color: #1A1A1A;font-weight: 600;margin: 0 0 12px;line-height: 1.8;">
    <span leaf="">问：问题占位内容？</span>
  </p>
  <p style="font-size: 14px;color: #3D3D3D;margin: 0;line-height: 2.0;">
    <span leaf="">答：回答占位内容，保持简洁明了。</span>
  </p>
</section>
```

---

## 组件 24 CTA 行动呼吁（克制的墨线框）

```html
<section style="margin: 36px 20px;padding: 28px 24px;border: 1px solid #1A1A1A;text-align: center;">
  <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 16px;color: #1A1A1A;font-weight: 600;margin: 0 0 8px;letter-spacing: 0.8px;">
    <span leaf="">行动呼吁标题占位</span>
  </p>
  <p style="font-size: 13px;color: #9E9E9E;margin: 0;letter-spacing: 0.5px;">
    <span leaf="">补充说明占位</span>
  </p>
</section>
```

---

## 组件 25 水墨留白装饰分隔（纯装饰，可选）

> 居中三个小墨点，模拟水墨画中的散点皴法，用于章节间需要更柔和过渡时。

```html
<section style="text-align: center;margin: 48px 0;letter-spacing: 16px;">
  <span style="font-size: 6px;color: #D9D9D9;"><span leaf="">●  ●  ●</span></span>
</section>
```

---

## 完整文章模板骨架

```html
<section style="max-width: 677px;margin: 0 auto;background: #FAFAF8;font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;color: #3D3D3D;line-height: 2.0;letter-spacing: 0.5px;overflow-x: hidden;">

  <!-- 1. 开头引言卡片（浓淡墨线 + 衬线大字） -->
  <!-- 组件 2 -->

  <!-- 2. 前言正文（开场白） -->
  <section style="padding: 0 0 20px;">
    <!-- 组件 6 正文段落 × N -->
  </section>

  <!-- 3. 目录导读 -->
  <!-- 组件 3 水墨目录（壹贰叁编号） -->

  <!-- 4. 章节分割线 -->
  <!-- 组件 4 墨色渐隐线 -->

  <!-- 5. 第一章 -->
  <!-- 组件 5（壹 + 衬线大标题 + 短墨线） -->
  <!--   组件 6 正文 + 组件 7 高亮 + 组件 8 引用 + 组件 9 提示 + 组件 10 图片 + 组件 12 数据卡片 -->

  <!-- 6. 章节分割线 -->

  <!-- 7. 第二章 -->
  <!-- 组件 5（贰） -->

  <!-- ... 更多章节 ... -->

  <!-- 8. 章节分割线 -->

  <!-- 9. 结语章节 -->
  <!-- 组件 5（末 变体） -->

  <!-- 10. 结尾分割线 -->
  <!-- 组件 14（朱砂红「完」字印章） -->

  <!-- 11. 尾部签名 -->
  <!-- 组件 15 -->

</section>
```

---

## 视觉层级设计（3 层递进）

| 层级 | 样式 | 用途 | 频率 |
|------|------|------|------|
| **浓墨层** | 浓墨加粗 `color:#1A1A1A;font-weight:700` | 核心概念首次出现、章节标题 | 全文 ≤5 处 |
| **标记层** | 温暖浅褐下划线 `#B8B0A8` | 正文关键词强调 | 每段 1~2 处 |
| **印章层** | 朱砂红 `#C23B22` | END 落款、极核心概念印章标记 | 全文 ≤2 处 |

**克制原则**：
- 朱砂红（`#C23B22`）**全文仅出现 1~2 次**：END 落款必用，另可用于文章最核心的一个印章式标记
- 不用色块底色——引用/提示统一用墨线 + 大留白
- 中文大写数字（壹贰叁）替代阿拉伯数字，增强书卷气
- 章节间留白 72px+，比其他主题更大，呼吸感极强
- 所有圆角极小（1px）或不用——方正线条更符合水墨气质

---

## 文章类型 → 组件组合配方

| 文章类型 | 核心组件组合 | 点缀组件 |
|---|---|---|
| 深度随笔/文化评论（最佳场景） | 正文 6 + 居中衬线引用 8a + 加粗结论段 11 | 淡墨旁注 8c |
| 读书笔记/知识札记 | 正文 6 + 要点列表 12 + 暖灰标签 7b | 提示块 9 |
| 艺术鉴赏/展览评介 | 正文 6 + 图片容器 10 + 居中引用 8a | 印章标记 16 |
| 观点分析/社评 | 正文 6 + 对比卡片 22 + 加粗结论段 11 | 左竖条引用 8b |
| 访谈/人物记 | 正文 6 + 左竖条引用 8b + 居中引用 8a | 淡墨旁注 8c |
| 教程指南（弱契合，建议换主题） | 正文 6 + 步骤编号 17 + 代码块 18 | 提示块 9 |

所有类型共用固定结构：引言卡 2 + 目录 3 + 章节标题 5 + 分割线 4 + END 14 + 签名 15。

---

## Markdown → 水墨清韵排版映射规则

| Markdown 元素 | 对应组件 | 说明 |
|---|---|---|
| `# 标题` | 不使用 | 公众号文章标题在平台设置 |
| `> 引言金句` | 组件 2 浓淡墨线引言卡片 | 文章开头，衬线大字居中 |
| `## 章节标题` | 组件 5 章节标题 | 中文大写数字 + 衬线大标题 + 短墨线，结语用「末」 |
| 普通段落 | 组件 6 正文段落 | 默认样式，主动标记关键词下划线 |
| `**加粗文字**` | 组件 7a 普通加粗（默认）或浓墨加粗（锚点） | 普通加粗为主 |
| `==高亮文字==` | 组件 7b 暖灰底深字标签 | 核心概念 |
| `<u>下划线</u>` | 组件 7d 温暖浅褐下划线 | 1.5px `#B8B0A8` |
| `~~荧光笔~~` | 组件 7e 极浅暖灰荧光笔 | 底部半高亮，偶尔用 |
| `> 引用段落`（金句） | 组件 8a 居中衬线墨线引用 | 核心金句 |
| `> 引用段落`（旁注） | 组件 8b 左竖条引用 | 补充说明 |
| 极轻量旁注 | 组件 8c 淡墨旁注 | 字色最浅 |
| `!> 提示文字` | 组件 9 提示块 | 墨色竖条 +「按语」标签 |
| `![](图片)` | 组件 10 图片容器 | 淡墨线框 |
| 数据展示 | 组件 12 数据卡片组 | 衬线大字 + 中文大写数字 |
| 要点列表 | 组件 12 要点列表版 | 中文大写编号 + 淡墨线分隔 |
| 行内标签 | 组件 13 标签胶囊 | 暖灰底为默认 |
| `---` | 组件 4 章节分割线 | 墨色渐隐线 + 72px 留白 |
| 文末 | 组件 14 + 15 | 朱砂「完」字 + 签名 |
