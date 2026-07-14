# 公众号排版组件库 —— 国美·青石幽蓝（Azure Stone）

> **使用说明**：本组件库为「国美·青石幽蓝」主题，所有组件使用**内联样式**，可直接复制粘贴到微信公众号编辑器。
>
> **设计风格**：取法中国传统青绿山水与龙泉青瓷色系，以石青（`#3B6B8A`）为主色，配以烟灰蓝、月白等冷调中式色彩。整体气质：幽静、深邃、文人气。大面积冷白留白 + 青色细线勾勒 + 衬线宋体标题。比水墨主题多一分色彩层次，比朱印主题更冷静内敛。适合知识分享、深度思考、人文社科类内容。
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
主色调（石青）：    #3B6B8A（青瓷色，章节标题/结构线/锚点强调）
辅助青色（月白）：  #C5D8E0（极浅青蓝，标签底色/轻量装饰）
深青色：            #2A4F65（深石青，标题色）
标题色：            #1E2D36（青墨近黑）
正文色：            #404A50（青灰，沉稳冷调）
辅助文字色：        #8A9CA5（烟灰蓝，署名/说明）
细线色：            #D5DEE3（浅青灰细线）
底色：              #F8FAFB（冷白，微微偏蓝的纸面感）
下划线标记色：      #A0BCC8（浅石青，正文关键词专用）
荧光笔色：          #DDE9EE（极浅青蓝，底部半高亮）
标签底色：          #E8F0F3（浅青灰底）
标签文字色：        #2D5A70（深青，标签文字）
点缀暖色：          #C49A6C（暖铜色，全篇 ≤2 处，如落款/印章）

正文字号：          15px
行高：              1.9
字间距：            0.4px
段落间距：          26px+
章节上下留白：      68px+
内容区边距：        0 18px

标题字体：          'Noto Serif SC', 'Source Han Serif SC', Georgia, 'Times New Roman', serif
正文字体：          -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif
```

---

## 组件 1 全局容器

```html
<section style="max-width: 677px;margin: 0 auto;background: #F8FAFB;font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;color: #404A50;line-height: 1.9;letter-spacing: 0.4px;overflow-x: hidden;">

  <!-- 所有组件放在这里 -->

</section>
```

---

## 组件 2 开头引言卡片（青石双线 + 衬线大字 + 暖铜署名）

> 上方一条 2px 石青线，下方一条 1px 浅青灰线，冷调层次分明。衬线大字居中。右下署名用暖铜色点缀，冷暖对比。

```html
<section style="margin: 36px 18px 52px;padding: 44px 24px;border-top: 2px solid #3B6B8A;border-bottom: 1px solid #D5DEE3;text-align: center;background: #F8FAFB;">
  <p style="font-family: 'Noto Serif SC', 'Source Han Serif SC', Georgia, serif;font-size: 19px;font-weight: 600;color: #1E2D36;margin: 0 0 28px;line-height: 1.9;letter-spacing: 1px;">
    <span leaf="">开篇金句占位，</span><br><span leaf="">青石幽蓝间自有深意。</span>
  </p>
  <p style="font-size: 12px;color: #C49A6C;margin: 0;letter-spacing: 2px;">
    <span leaf="">—— 署名占位</span>
  </p>
</section>
```

---

## 组件 3 前言导读区域（青石目录）

> 石青顶线 + 三列等宽 + 浅青灰底线。编号用石青色衬线体。

```html
<section style="padding: 0 18px 48px;">
  <p style="font-size: 10px;color: #8A9CA5;margin: 0 0 20px;letter-spacing: 3px;">
    <span leaf="">纲 · 要</span>
  </p>
  <section style="border-top: 2px solid #3B6B8A;">
    <section style="display: flex;">
      <section style="flex: 1;padding: 18px 12px 18px 0;border-bottom: 1px solid #D5DEE3;border-right: 1px solid #D5DEE3;margin-right: 16px;">
        <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 16px;color: #3B6B8A;font-weight: 700;margin: 0 0 6px;line-height: 1;"><span leaf="">壹</span></p>
        <p style="font-size: 13px;color: #404A50;margin: 0;line-height: 1.5;"><span leaf="">第一个章节要点</span></p>
      </section>
      <section style="flex: 1;padding: 18px 12px 18px 0;border-bottom: 1px solid #D5DEE3;border-right: 1px solid #D5DEE3;margin-right: 16px;">
        <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 16px;color: #3B6B8A;font-weight: 700;margin: 0 0 6px;line-height: 1;"><span leaf="">贰</span></p>
        <p style="font-size: 13px;color: #404A50;margin: 0;line-height: 1.5;"><span leaf="">第二个章节要点</span></p>
      </section>
      <section style="flex: 1;padding: 18px 0 18px 0;border-bottom: 1px solid #D5DEE3;">
        <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 16px;color: #3B6B8A;font-weight: 700;margin: 0 0 6px;line-height: 1;"><span leaf="">叁</span></p>
        <p style="font-size: 13px;color: #404A50;margin: 0;line-height: 1.5;"><span leaf="">第三个章节要点</span></p>
      </section>
    </section>
  </section>
</section>
```

---

## 组件 4 章节分割线（青色渐隐线 + 大留白）

> 石青从左起笔，渐隐至透明，如青瓷釉面上的冰裂纹。

```html
<section style="padding: 0 18px;">
  <section style="height: 1px;background: linear-gradient(90deg, #3B6B8A 0%, #D5DEE3 50%, transparent 100%);margin: 68px 0 0;">
    <span leaf=""><br></span>
  </section>
</section>
```

---

## 组件 5 章节标题组件（石青圆点编号 + 衬线标题 + 短青线）

> 石青实心小圆点 + 青色小字编号，衬线中文大标题，标题下方一条短石青线（36px 宽）。

```html
<section style="margin-top: 68px;margin-bottom: 32px;padding: 0 18px;">
  <section style="display: flex;align-items: center;margin-bottom: 12px;">
    <span style="display: inline-block;width: 8px;height: 8px;background: #3B6B8A;border-radius: 50%;margin-right: 8px;"><span leaf=""><br></span></span>
    <p style="font-size: 11px;color: #3B6B8A;font-weight: 600;letter-spacing: 2px;margin: 0;">
      <span leaf="">壹</span>
    </p>
  </section>
  <h3 style="font-family: 'Noto Serif SC', 'Source Han Serif SC', Georgia, serif;font-size: 21px;font-weight: 700;color: #1E2D36;margin: 0 0 14px;letter-spacing: 0.8px;line-height: 1.5;">
    <span leaf="">章节标题占位</span>
  </h3>
  <section style="width: 36px;height: 2px;background: #3B6B8A;">
    <span leaf=""><br></span>
  </section>

  <!-- 本章节正文内容放在这里 -->

</section>
```

**结语章节变体**（编号用「末」，圆点变空心）：

```html
<section style="display: flex;align-items: center;margin-bottom: 12px;">
  <span style="display: inline-block;width: 8px;height: 8px;border: 1.5px solid #3B6B8A;border-radius: 50%;margin-right: 8px;"><span leaf=""><br></span></span>
  <p style="font-size: 11px;color: #3B6B8A;font-weight: 600;letter-spacing: 2px;margin: 0;">
    <span leaf="">末</span>
  </p>
</section>
```

---

## 组件 6 正文段落

> **关键规则**：每段标记 1~2 个关键词，用浅石青下划线（7d）标记。

**基础段落**：

```html
<p style="margin-bottom: 26px;font-size: 15px;line-height: 1.9;text-align: justify;color: #404A50;padding: 0 18px;letter-spacing: 0.4px;">
  <span leaf="">正文内容占位，15px 字号，1.9 倍行高。青灰正文色冷静舒适。</span>
</p>
```

**带关键词下划线标记的段落**（推荐默认使用）：

```html
<p style="margin-bottom: 26px;font-size: 15px;line-height: 1.9;text-align: justify;color: #404A50;padding: 0 18px;letter-spacing: 0.4px;">
  <span leaf="">正文内容前半部分，</span>
  <span style="border-bottom: 1.5px solid #A0BCC8;font-weight: 500;"><span leaf="">浅石青下划线标记关键语句</span></span>
  <span leaf="">，后半部分继续阐述。</span>
</p>
```

---

## 组件 7 正文高亮样式（4 种变体）

> **核心理念**：石青为骨，暖铜点睛。整体冷调中偶见温暖。
>
> **使用优先级**：
> 1. **7d 浅石青下划线** —— 正文默认标记
> 2. **7a 加粗（深青/石青锚点）** —— 加粗为主
> 3. **7b 浅青灰底深字标签** —— 核心概念（每篇 2~4 个）
> 4. **7e 极浅青蓝荧光笔** —— 偶尔用

### 7a. 加粗强调

普通加粗（默认）：
```html
<strong style="color: #1E2D36;"><span leaf="">普通加粗强调</span></strong>
```

石青加粗（仅限关键锚点，全文 ≤5 处）：
```html
<strong style="color: #3B6B8A;"><span leaf="">石青加粗，仅用于核心概念</span></strong>
```

### 7b. 浅青灰底深字标签

```html
<span style="background: #E8F0F3;color: #2D5A70;padding: 2px 8px;border-radius: 2px;font-weight: 600;font-size: 14px;"><span leaf="">关键词标签</span></span>
```

### 7c. 留空（本风格不设此变体）

### 7d. 浅石青下划线 —— 最常用

```html
<span style="border-bottom: 1.5px solid #A0BCC8;font-weight: 500;"><span leaf="">下划线标记的关键词</span></span>
```

### 7e. 极浅青蓝荧光笔效果

```html
<span style="background: linear-gradient(180deg, transparent 60%, #DDE9EE 60%);font-weight: 600;color: #1E2D36;"><span leaf="">荧光笔效果的重要长句</span></span>
```

---

## 组件 8 引用块（3 种变体）

### 8a. 石青双线居中引用（核心金句）

> 上方石青粗线 + 下方浅青灰线，衬线字体居中。冷调幽静。

```html
<section style="margin: 40px 18px;padding: 36px 24px;border-top: 2px solid #3B6B8A;border-bottom: 1px solid #D5DEE3;text-align: center;background: #F8FAFB;">
  <p style="font-family: 'Noto Serif SC', 'Source Han Serif SC', Georgia, serif;font-size: 17px;font-weight: 600;color: #1E2D36;margin: 0;line-height: 1.9;letter-spacing: 0.8px;">
    <span leaf="">「核心金句占位，青石色调中字字沉静。」</span>
  </p>
</section>
```

### 8b. 石青左竖条引用（旁注/补充）

```html
<section style="border-left: 2px solid #3B6B8A;padding: 12px 20px;margin: 0 18px 30px;background: #F8FAFB;">
  <p style="font-size: 14px;color: #404A50;margin: 0;line-height: 1.9;text-align: justify;">
    <span leaf="">旁注或补充说明占位。</span>
  </p>
</section>
```

### 8c. 浅青灰轻量旁注

```html
<section style="border-left: 1px solid #D5DEE3;padding: 8px 16px;margin: 0 18px 28px;">
  <p style="font-size: 13px;color: #8A9CA5;margin: 0;line-height: 1.9;text-align: justify;">
    <span leaf="">极轻量旁注占位。</span>
  </p>
</section>
```

---

## 组件 9 提示块（石青竖条 + 小标签）

```html
<section style="margin: 0 18px 32px;padding: 18px 20px;border-left: 2px solid #3B6B8A;">
  <p style="font-size: 10px;color: #3B6B8A;font-weight: 600;letter-spacing: 3px;margin: 0 0 8px;">
    <span leaf="">札 · 记</span>
  </p>
  <p style="font-size: 14px;color: #404A50;margin: 0;line-height: 1.9;">
    <span leaf="">重要提示或核心结论占位。</span>
  </p>
</section>
```

---

## 组件 10 图片容器

```html
<section style="margin: 0 18px 10px;border: 1px solid #D5DEE3;">
  <section style="margin: 0;overflow: hidden;">
    <span leaf=""><img src="图片URL" style="max-width: 100%;display: block;"></span>
  </section>
</section>
```

图片 + 说明文字：

```html
<section style="margin: 0 18px 8px;border: 1px solid #D5DEE3;">
  <section style="margin: 0;overflow: hidden;">
    <span leaf=""><img src="图片URL" style="max-width: 100%;display: block;"></span>
  </section>
</section>
<p style="font-size: 12px;color: #8A9CA5;text-align: center;margin: 8px 18px 32px;letter-spacing: 1px;">
  <span leaf="">— 图说占位</span>
</p>
```

---

## 组件 11 加粗结论段落

```html
<p style="margin-bottom: 26px;font-size: 15px;line-height: 1.9;text-align: justify;font-weight: 600;color: #1E2D36;padding: 0 18px;letter-spacing: 0.4px;">
  <span leaf="">加粗的结论性短句占位。</span>
</p>
```

结合荧光笔变体：

```html
<p style="margin-bottom: 26px;font-size: 15px;line-height: 1.9;text-align: justify;font-weight: 600;color: #1E2D36;padding: 0 18px;letter-spacing: 0.4px;">
  <span style="background: linear-gradient(180deg, transparent 60%, #DDE9EE 60%);"><span leaf="">浅青蓝荧光笔结论句占位。</span></span>
</p>
```

---

## 组件 12 数据/要点卡片组

### 两列版（石青顶线 + 浅青灰底线）

```html
<section style="display: flex;margin: 0 18px 32px;">
  <section style="flex: 1;border-top: 2px solid #3B6B8A;border-bottom: 1px solid #D5DEE3;padding: 24px 16px;margin-right: 12px;text-align: center;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 32px;font-weight: 700;color: #3B6B8A;margin: 0 0 8px;line-height: 1;"><span leaf="">72%</span></p>
    <p style="font-size: 11px;color: #8A9CA5;margin: 0;letter-spacing: 1px;"><span leaf="">数据说明占位</span></p>
  </section>
  <section style="flex: 1;border-top: 2px solid #3B6B8A;border-bottom: 1px solid #D5DEE3;padding: 24px 16px;text-align: center;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 32px;font-weight: 700;color: #3B6B8A;margin: 0 0 8px;line-height: 1;"><span leaf="">5项</span></p>
    <p style="font-size: 11px;color: #8A9CA5;margin: 0;letter-spacing: 1px;"><span leaf="">数据说明占位</span></p>
  </section>
</section>
```

### 要点列表版

```html
<section style="margin: 0 18px 32px;border-top: 1px solid #D5DEE3;">
  <section style="display: flex;align-items: baseline;padding: 16px 0;border-bottom: 1px solid #D5DEE3;">
    <section style="display: flex;align-items: center;margin-right: 12px;">
      <span style="display: inline-block;width: 6px;height: 6px;background: #3B6B8A;border-radius: 50%;margin-right: 6px;"><span leaf=""><br></span></span>
      <p style="font-size: 11px;color: #3B6B8A;font-weight: 600;letter-spacing: 1px;margin: 0;"><span leaf="">壹</span></p>
    </section>
    <p style="font-size: 14px;color: #404A50;margin: 0;line-height: 1.8;flex: 1;"><span leaf="">要点占位内容</span></p>
  </section>
  <section style="display: flex;align-items: baseline;padding: 16px 0;border-bottom: 1px solid #D5DEE3;">
    <section style="display: flex;align-items: center;margin-right: 12px;">
      <span style="display: inline-block;width: 6px;height: 6px;background: #3B6B8A;border-radius: 50%;margin-right: 6px;"><span leaf=""><br></span></span>
      <p style="font-size: 11px;color: #3B6B8A;font-weight: 600;letter-spacing: 1px;margin: 0;"><span leaf="">贰</span></p>
    </section>
    <p style="font-size: 14px;color: #404A50;margin: 0;line-height: 1.8;flex: 1;"><span leaf="">要点占位内容</span></p>
  </section>
  <section style="display: flex;align-items: baseline;padding: 16px 0;border-bottom: 1px solid #D5DEE3;">
    <section style="display: flex;align-items: center;margin-right: 12px;">
      <span style="display: inline-block;width: 6px;height: 6px;background: #3B6B8A;border-radius: 50%;margin-right: 6px;"><span leaf=""><br></span></span>
      <p style="font-size: 11px;color: #3B6B8A;font-weight: 600;letter-spacing: 1px;margin: 0;"><span leaf="">叁</span></p>
    </section>
    <p style="font-size: 14px;color: #404A50;margin: 0;line-height: 1.8;flex: 1;"><span leaf="">要点占位内容</span></p>
  </section>
</section>
```

---

## 组件 13 标签胶囊

### 浅青灰底深字（默认）

```html
<span style="display: inline-block;background: #E8F0F3;color: #2D5A70;font-size: 11px;font-weight: 600;padding: 2px 10px;border-radius: 2px;margin-right: 6px;letter-spacing: 0.5px;"><span leaf="">标签名</span></span>
```

### 石青描边（轻量）

```html
<span style="display: inline-block;border: 1px solid #A0BCC8;color: #3B6B8A;font-size: 11px;font-weight: 500;padding: 2px 10px;border-radius: 2px;margin-right: 6px;letter-spacing: 0.5px;"><span leaf="">标签名</span></span>
```

---

## 组件 14 END 结尾分割线（暖铜点缀收尾）

> 居中暖铜色「完」字，与通篇冷调形成温暖收束。左右各一条石青渐隐线。

```html
<section style="padding: 0 18px;">
  <section style="text-align: center;margin: 52px 0 40px;">
    <section style="display: flex;align-items: center;justify-content: center;">
      <span style="height: 1px;width: 48px;background: linear-gradient(90deg, transparent, #D5DEE3);margin-right: 16px;"></span>
      <span style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 12px;color: #C49A6C;letter-spacing: 2px;font-weight: 600;"><span leaf="">完</span></span>
      <span style="height: 1px;width: 48px;background: linear-gradient(90deg, #D5DEE3, transparent);margin-left: 16px;"></span>
    </section>
  </section>
</section>
```

---

## 组件 15 尾部作者签名区

```html
<section style="padding: 0 18px 44px;">
  <p style="margin-bottom: 26px;font-size: 15px;line-height: 1.9;text-align: justify;color: #404A50;letter-spacing: 0.4px;">
    <span leaf="">我是 {{作者名}}，{{一句话简介占位}}。</span>
  </p>
  <p style="margin-bottom: 26px;font-size: 15px;line-height: 1.9;text-align: justify;color: #404A50;letter-spacing: 0.4px;">
    <span leaf="">如果你觉得今天这篇有收获，欢迎</span>
    <strong style="color: #3B6B8A;"><span leaf="">点赞、在看、转发</span></strong>
    <span leaf="">三连，我们下篇见。</span>
  </p>
</section>
```

---

## 组件 16 暖铜落款标记（全篇 ≤2 处）

> 暖铜色圆形小标记，用于文章最核心的一两个概念，冷暖对比点睛。

```html
<span style="display: inline-block;border: 1.5px solid #C49A6C;color: #C49A6C;font-size: 11px;font-weight: 600;padding: 1px 8px;border-radius: 10px;letter-spacing: 0.5px;"><span leaf="">核心标记</span></span>
```

---

## 组件 17 步骤编号标签

```html
<section style="display: flex;align-items: flex-start;margin: 0 18px 24px;">
  <section style="display: flex;align-items: center;min-width: 40px;padding-top: 2px;">
    <span style="display: inline-block;width: 8px;height: 8px;background: #3B6B8A;border-radius: 50%;margin-right: 6px;"><span leaf=""><br></span></span>
    <span style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 14px;color: #3B6B8A;font-weight: 700;"><span leaf="">壹</span></span>
  </section>
  <section style="flex: 1;padding-left: 10px;">
    <p style="font-size: 15px;color: #1E2D36;margin: 0 0 8px;font-weight: 600;line-height: 1.8;"><span leaf="">步骤标题占位</span></p>
    <p style="font-size: 14px;color: #404A50;margin: 0;line-height: 1.9;"><span leaf="">步骤说明占位。</span></p>
  </section>
</section>
```

---

## 组件 18 代码块

```html
<section style="margin: 0 18px 32px;padding: 20px;background: #E8F0F3;border-left: 2px solid #3B6B8A;">
  <p style="font-family: 'Menlo', 'Monaco', 'Courier New', monospace;font-size: 13px;color: #2A4F65;margin: 0;line-height: 1.8;word-break: break-all;">
    <span leaf="">代码内容占位</span>
  </p>
</section>
```

---

## 组件 19 行内代码

```html
<span style="background: #E8F0F3;color: #2D5A70;padding: 2px 6px;border-radius: 2px;font-family: 'Menlo', 'Monaco', 'Courier New', monospace;font-size: 13px;"><span leaf="">code</span></span>
```

---

## 组件 20 无序列表

```html
<section style="padding: 0 18px;margin-bottom: 26px;">
  <section style="display: flex;align-items: flex-start;margin-bottom: 12px;">
    <span style="display: inline-block;width: 5px;height: 5px;background: #3B6B8A;border-radius: 50%;margin-right: 10px;margin-top: 10px;"><span leaf=""><br></span></span>
    <p style="font-size: 15px;color: #404A50;margin: 0;line-height: 1.9;flex: 1;"><span leaf="">列表项占位内容</span></p>
  </section>
  <section style="display: flex;align-items: flex-start;margin-bottom: 12px;">
    <span style="display: inline-block;width: 5px;height: 5px;background: #3B6B8A;border-radius: 50%;margin-right: 10px;margin-top: 10px;"><span leaf=""><br></span></span>
    <p style="font-size: 15px;color: #404A50;margin: 0;line-height: 1.9;flex: 1;"><span leaf="">列表项占位内容</span></p>
  </section>
</section>
```

---

## 组件 21 有序列表

```html
<section style="padding: 0 18px;margin-bottom: 26px;">
  <section style="display: flex;align-items: flex-start;margin-bottom: 12px;">
    <span style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 13px;color: #3B6B8A;font-weight: 600;margin-right: 10px;min-width: 20px;"><span leaf="">一、</span></span>
    <p style="font-size: 15px;color: #404A50;margin: 0;line-height: 1.9;flex: 1;"><span leaf="">列表项占位内容</span></p>
  </section>
  <section style="display: flex;align-items: flex-start;margin-bottom: 12px;">
    <span style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 13px;color: #3B6B8A;font-weight: 600;margin-right: 10px;min-width: 20px;"><span leaf="">二、</span></span>
    <p style="font-size: 15px;color: #404A50;margin: 0;line-height: 1.9;flex: 1;"><span leaf="">列表项占位内容</span></p>
  </section>
</section>
```

---

## 组件 22 对比卡片

```html
<section style="display: flex;margin: 0 18px 32px;">
  <section style="flex: 1;border-top: 2px solid #3B6B8A;border-bottom: 1px solid #D5DEE3;padding: 20px 16px 20px 0;margin-right: 12px;">
    <p style="font-size: 11px;color: #3B6B8A;margin: 0 0 8px;letter-spacing: 2px;font-weight: 600;"><span leaf="">正</span></p>
    <p style="font-size: 14px;color: #404A50;margin: 0;line-height: 1.8;"><span leaf="">正面观点占位</span></p>
  </section>
  <section style="flex: 1;border-top: 2px solid #D5DEE3;border-bottom: 1px solid #D5DEE3;padding: 20px 0 20px 16px;">
    <p style="font-size: 11px;color: #8A9CA5;margin: 0 0 8px;letter-spacing: 2px;font-weight: 600;"><span leaf="">反</span></p>
    <p style="font-size: 14px;color: #404A50;margin: 0;line-height: 1.8;"><span leaf="">反面观点占位</span></p>
  </section>
</section>
```

---

## 组件 23 FAQ 问答区

```html
<section style="margin: 0 18px 28px;border-bottom: 1px solid #D5DEE3;padding-bottom: 20px;">
  <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 15px;color: #3B6B8A;font-weight: 600;margin: 0 0 12px;line-height: 1.8;">
    <span leaf="">问：问题占位？</span>
  </p>
  <p style="font-size: 14px;color: #404A50;margin: 0;line-height: 1.9;">
    <span leaf="">答：回答占位。</span>
  </p>
</section>
```

---

## 组件 24 CTA 行动呼吁

```html
<section style="margin: 36px 18px;padding: 28px 24px;border: 1.5px solid #3B6B8A;text-align: center;background: #F8FAFB;">
  <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 16px;color: #1E2D36;font-weight: 600;margin: 0 0 8px;letter-spacing: 0.8px;">
    <span leaf="">行动呼吁标题占位</span>
  </p>
  <p style="font-size: 13px;color: #8A9CA5;margin: 0;letter-spacing: 0.5px;">
    <span leaf="">补充说明占位</span>
  </p>
</section>
```

---

## 组件 25 青石圆点装饰分隔

> 三个小石青圆点，用于需要柔和过渡的段落间。

```html
<section style="text-align: center;margin: 40px 0;letter-spacing: 12px;">
  <span style="font-size: 6px;color: #A0BCC8;"><span leaf="">●  ●  ●</span></span>
</section>
```

---

## 完整文章模板骨架

```html
<section style="max-width: 677px;margin: 0 auto;background: #F8FAFB;font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;color: #404A50;line-height: 1.9;letter-spacing: 0.4px;overflow-x: hidden;">

  <!-- 1. 开头引言卡片（石青双线 + 衬线大字 + 暖铜署名） -->
  <!-- 组件 2 -->

  <!-- 2. 前言正文 -->
  <section style="padding: 0 0 20px;">
    <!-- 组件 6 正文段落 × N -->
  </section>

  <!-- 3. 目录导读 -->
  <!-- 组件 3 青石目录（石青顶线 + 壹贰叁编号） -->

  <!-- 4. 章节分割线 -->
  <!-- 组件 4 青色渐隐线 -->

  <!-- 5. 第一章 -->
  <!-- 组件 5（石青圆点 + 壹 + 衬线大标题 + 短青线） -->
  <!--   组件 6 正文 + 组件 7 高亮 + 组件 8 引用 + 组件 9 提示 + 组件 10 图片 -->

  <!-- 6. 章节分割线 -->

  <!-- 7. 第二章 -->
  <!-- 组件 5（贰） -->

  <!-- ... 更多章节 ... -->

  <!-- 8. 章节分割线 -->

  <!-- 9. 结语章节 -->
  <!-- 组件 5（末，空心圆点变体） -->

  <!-- 10. 结尾 -->
  <!-- 组件 14（暖铜「完」字） -->

  <!-- 11. 签名 -->
  <!-- 组件 15 -->

</section>
```

---

## 视觉层级设计（3 层递进）

| 层级 | 样式 | 用途 | 频率 |
|------|------|------|------|
| **石青层** | 石青结构线/圆点/加粗 `#3B6B8A` | 章节标题、编号、结构性元素 | 结构性使用 |
| **标记层** | 浅石青下划线 `#A0BCC8` | 正文关键词标记 | 每段 1~2 处 |
| **暖铜层** | 暖铜 `#C49A6C` | END 落款、极核心标记 | 全文 ≤2 处 |

**克制原则**：
- 石青色（`#3B6B8A`）用于结构元素（标题、编号圆点、顶线），克制但不吝啬
- 暖铜色（`#C49A6C`）仅用于 END 落款 + 引言署名，全篇不超过 2 处——冷暖点睛
- 背景色始终为冷白（`#F8FAFB`），不用色块填充
- 圆点元素（实心/空心）是本主题标志性语言，圆角 ≤2px

---

## 文章类型 → 组件组合配方

| 文章类型 | 核心组件组合 | 点缀组件 |
|---|---|---|
| 深度思考/知识分享（最佳场景） | 正文 6 + 双线引用 8a + 加粗结论 11 | 浅青旁注 8c |
| 人文社科评论 | 正文 6 + 双线引用 8a + 对比卡片 22 | 暖铜标记 16 |
| 读书笔记/学术札记 | 正文 6 + 要点列表 12 + 浅青标签 7b | 提示块 9 |
| 技术深度解析 | 正文 6 + 代码块 18 + 步骤编号 17 | 数据卡片 12 |
| 产品评测/清单 | 正文 6 + 数据卡片 12 + 浅青标签 7b | 提示块 9 |
| 访谈/人物志 | 正文 6 + 石青竖条引用 8b + 双线引用 8a | 浅青旁注 8c |

所有类型共用：引言卡 2 + 目录 3 + 章节标题 5 + 分割线 4 + END 14 + 签名 15。

---

## Markdown → 青石幽蓝排版映射规则

| Markdown 元素 | 对应组件 | 说明 |
|---|---|---|
| `# 标题` | 不使用 | 公众号文章标题在平台设置 |
| `> 引言金句` | 组件 2 石青双线引言卡 | 衬线大字 + 暖铜署名 |
| `## 章节标题` | 组件 5 章节标题 | 石青圆点 + 衬线标题 + 短青线，结语用空心圆点 +「末」 |
| 普通段落 | 组件 6 正文段落 | 标记关键词下划线 |
| `**加粗文字**` | 组件 7a 普通加粗（默认）或石青加粗（锚点） | 普通加粗为主 |
| `==高亮文字==` | 组件 7b 浅青灰底深字标签 | 核心概念 |
| `<u>下划线</u>` | 组件 7d 浅石青下划线 | 1.5px `#A0BCC8` |
| `~~荧光笔~~` | 组件 7e 极浅青蓝荧光笔 | 偶尔用 |
| `> 引用段落`（金句） | 组件 8a 石青双线引用 | 核心金句 |
| `> 引用段落`（旁注） | 组件 8b 石青竖条引用 | 补充说明 |
| 极轻量旁注 | 组件 8c 浅青灰旁注 | 最轻量 |
| `!> 提示文字` | 组件 9 提示块 | 石青竖条 +「札记」 |
| `![](图片)` | 组件 10 图片容器 | 浅青灰线框 |
| 数据展示 | 组件 12 数据卡片组 | 石青顶线 + 衬线大字 |
| 要点列表 | 组件 12 要点列表版 | 圆点 + 编号 + 浅青线 |
| 行内标签 | 组件 13 标签胶囊 | 浅青灰底为默认 |
| `---` | 组件 4 章节分割线 | 青色渐隐线 + 68px 留白 |
| 文末 | 组件 14 + 15 | 暖铜「完」字 + 签名 |
