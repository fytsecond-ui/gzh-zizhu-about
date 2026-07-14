# 公众号排版组件库 —— 国美·朱印雅致（Vermillion Seal）

> **使用说明**：本组件库为「国美·朱印雅致」主题，所有组件使用**内联样式**，可直接复制粘贴到微信公众号编辑器。
>
> **设计风格**：取法中国传统篆刻与印章文化，以暖白为底、朱红为魂、墨色为骨。核心视觉语言是"印章"——朱红方框、细朱线分隔、篆体气质的标题体系。配色克制优雅：大面积暖白与少量朱红形成"印屏留白"的东方构图，墨色承担正文阅读。整体气质：典雅、庄重、有仪式感。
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
主色调（朱红）：    #B5412B（正红偏暖，印泥色，克制使用）
辅助朱色（浅朱）：  #E8C5B8（极浅朱红，标签底色/轻量装饰）
标题色：            #2A2420（深褐墨，温暖的近黑色）
正文色：            #4A4440（暖灰褐，阅读舒适）
辅助文字色：        #A09890（暖灰，署名/说明）
细线色：            #E0D8D0（暖灰细线）
底色：              #FDFCFA（温暖米白，古宣质感）
下划线标记色：      #D4A69A（浅朱红，正文关键词专用）
荧光笔色：          #F0E0DA（极浅朱红底，半高亮）
标签底色：          #F5EDE8（浅朱灰底，胶囊标签用）
标签文字色：        #7A3A2A（深朱褐，胶囊标签文字）
印章红：            #B5412B（与主色同，印章/边框/强调专用）

正文字号：          15px
行高：              1.9
字间距：            0.5px
段落间距：          26px+
章节上下留白：      64px+
内容区边距：        0 18px

标题字体：          'Noto Serif SC', 'Source Han Serif SC', Georgia, 'Times New Roman', serif
正文字体：          -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif
```

---

## 组件 1 全局容器

```html
<section style="max-width: 677px;margin: 0 auto;background: #FDFCFA;font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;color: #4A4440;line-height: 1.9;letter-spacing: 0.5px;overflow-x: hidden;">

  <!-- 所有组件放在这里 -->

</section>
```

---

## 组件 2 开头引言卡片（朱红印框 + 衬线大字 + 落款）

> 四周朱红细线框（模拟印章边框），内部大留白 + 衬线大字金句居中。右下角一枚小「印」字模拟落款。

```html
<section style="margin: 40px 18px 56px;padding: 44px 28px 36px;border: 2px solid #B5412B;text-align: center;background: #FDFCFA;">
  <p style="font-family: 'Noto Serif SC', 'Source Han Serif SC', Georgia, serif;font-size: 20px;font-weight: 600;color: #2A2420;margin: 0 0 28px;line-height: 1.9;letter-spacing: 1px;">
    <span leaf="">开篇金句占位，</span><br><span leaf="">衬线字体在朱红印框中庄重典雅。</span>
  </p>
  <section style="display: flex;justify-content: flex-end;align-items: center;">
    <p style="font-size: 12px;color: #A09890;margin: 0 12px 0 0;letter-spacing: 2px;">
      <span leaf="">—— 署名占位</span>
    </p>
    <span style="display: inline-block;width: 22px;height: 22px;border: 1.5px solid #B5412B;text-align: center;line-height: 20px;font-family: 'Noto Serif SC', Georgia, serif;font-size: 10px;color: #B5412B;font-weight: 700;"><span leaf="">印</span></span>
  </section>
</section>
```

---

## 组件 3 前言导读区域（朱线目录）

> 三列等宽，用朱红细线顶边 + 暖灰底线分隔。编号用衬线体。

```html
<section style="padding: 0 18px 48px;">
  <p style="font-size: 10px;color: #A09890;margin: 0 0 20px;letter-spacing: 3px;">
    <span leaf="">篇 · 目</span>
  </p>
  <section style="border-top: 2px solid #B5412B;">
    <section style="display: flex;">
      <section style="flex: 1;padding: 18px 12px 18px 0;border-bottom: 1px solid #E0D8D0;border-right: 1px solid #E0D8D0;margin-right: 16px;">
        <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 16px;color: #B5412B;font-weight: 700;margin: 0 0 6px;line-height: 1;"><span leaf="">壹</span></p>
        <p style="font-size: 13px;color: #4A4440;margin: 0;line-height: 1.5;"><span leaf="">第一个章节要点</span></p>
      </section>
      <section style="flex: 1;padding: 18px 12px 18px 0;border-bottom: 1px solid #E0D8D0;border-right: 1px solid #E0D8D0;margin-right: 16px;">
        <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 16px;color: #B5412B;font-weight: 700;margin: 0 0 6px;line-height: 1;"><span leaf="">贰</span></p>
        <p style="font-size: 13px;color: #4A4440;margin: 0;line-height: 1.5;"><span leaf="">第二个章节要点</span></p>
      </section>
      <section style="flex: 1;padding: 18px 0 18px 0;border-bottom: 1px solid #E0D8D0;">
        <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 16px;color: #B5412B;font-weight: 700;margin: 0 0 6px;line-height: 1;"><span leaf="">叁</span></p>
        <p style="font-size: 13px;color: #4A4440;margin: 0;line-height: 1.5;"><span leaf="">第三个章节要点</span></p>
      </section>
    </section>
  </section>
</section>
```

---

## 组件 4 章节分割线（朱红渐隐线 + 大留白）

> 朱红从左起笔，渐隐至透明，如印泥划过纸面。

```html
<section style="padding: 0 18px;">
  <section style="height: 1px;background: linear-gradient(90deg, #B5412B 0%, #E0D8D0 50%, transparent 100%);margin: 64px 0 0;">
    <span leaf=""><br></span>
  </section>
</section>
```

---

## 组件 5 章节标题组件（朱红竖线 + 衬线标题 + 印章编号）

> 左侧一条 3px 朱红竖线（模拟印章边线），衬线中文大标题。编号用朱红小方框包裹。

```html
<section style="margin-top: 64px;margin-bottom: 32px;padding: 0 18px;">
  <section style="border-left: 3px solid #B5412B;padding-left: 16px;">
    <span style="display: inline-block;width: 24px;height: 24px;border: 1.5px solid #B5412B;text-align: center;line-height: 22px;font-family: 'Noto Serif SC', Georgia, serif;font-size: 11px;color: #B5412B;font-weight: 700;margin-bottom: 10px;"><span leaf="">壹</span></span>
    <h3 style="font-family: 'Noto Serif SC', 'Source Han Serif SC', Georgia, serif;font-size: 21px;font-weight: 700;color: #2A2420;margin: 0;letter-spacing: 0.8px;line-height: 1.5;">
      <span leaf="">章节标题占位</span>
    </h3>
  </section>

  <!-- 本章节正文内容放在这里 -->

</section>
```

**结语章节变体**（编号用「终」）：

```html
<span style="display: inline-block;width: 24px;height: 24px;border: 1.5px solid #B5412B;text-align: center;line-height: 22px;font-family: 'Noto Serif SC', Georgia, serif;font-size: 11px;color: #B5412B;font-weight: 700;margin-bottom: 10px;"><span leaf="">终</span></span>
```

---

## 组件 6 正文段落

> **关键规则**：每段标记 1~2 个关键词，用浅朱红下划线（7d）标记。

**基础段落**：

```html
<p style="margin-bottom: 26px;font-size: 15px;line-height: 1.9;text-align: justify;color: #4A4440;padding: 0 18px;letter-spacing: 0.5px;">
  <span leaf="">正文内容占位，15px 字号，1.9 倍行高。暖褐正文色阅读舒适，字间距 0.5px。</span>
</p>
```

**带关键词下划线标记的段落**（推荐默认使用）：

```html
<p style="margin-bottom: 26px;font-size: 15px;line-height: 1.9;text-align: justify;color: #4A4440;padding: 0 18px;letter-spacing: 0.5px;">
  <span leaf="">正文内容前半部分，</span>
  <span style="border-bottom: 1.5px solid #D4A69A;font-weight: 500;"><span leaf="">浅朱红下划线标记关键语句</span></span>
  <span leaf="">，后半部分继续阐述。</span>
</p>
```

---

## 组件 7 正文高亮样式（4 种变体）

> **核心理念**：朱红只作点缀，不可泛滥。正文强调以暖灰褐加粗为主，朱红仅用于印章式锚点。
>
> **使用优先级**：
> 1. **7d 浅朱红下划线** —— 正文默认标记
> 2. **7a 加粗（深褐/朱红锚点）** —— 加粗为主
> 3. **7b 浅朱灰底深字标签** —— 核心概念（每篇 2~4 个）
> 4. **7e 极浅朱红荧光笔** —— 偶尔用

### 7a. 加粗强调

普通加粗（默认）：
```html
<strong style="color: #2A2420;"><span leaf="">普通加粗强调</span></strong>
```

朱红加粗（仅限关键锚点，全文 ≤3 处）：
```html
<strong style="color: #B5412B;"><span leaf="">朱红加粗，极少使用</span></strong>
```

### 7b. 浅朱灰底深字标签

```html
<span style="background: #F5EDE8;color: #7A3A2A;padding: 2px 8px;border-radius: 1px;font-weight: 600;font-size: 14px;"><span leaf="">关键词标签</span></span>
```

### 7c. 留空（本风格不设此变体）

### 7d. 浅朱红下划线 —— 最常用

```html
<span style="border-bottom: 1.5px solid #D4A69A;font-weight: 500;"><span leaf="">下划线标记的关键词</span></span>
```

### 7e. 极浅朱红荧光笔效果

```html
<span style="background: linear-gradient(180deg, transparent 60%, #F0E0DA 60%);font-weight: 600;color: #2A2420;"><span leaf="">荧光笔效果的重要长句</span></span>
```

---

## 组件 8 引用块（3 种变体）

### 8a. 朱红印框居中引用（核心金句，视觉焦点最强）

> 四周朱红细线框，衬线字体居中，模拟印章中的文字。

```html
<section style="margin: 40px 18px;padding: 36px 24px;border: 1.5px solid #B5412B;text-align: center;background: #FDFCFA;">
  <p style="font-family: 'Noto Serif SC', 'Source Han Serif SC', Georgia, serif;font-size: 17px;font-weight: 600;color: #2A2420;margin: 0;line-height: 1.9;letter-spacing: 0.8px;">
    <span leaf="">「核心金句占位，朱红印框中字字千钧。」</span>
  </p>
</section>
```

### 8b. 朱红左竖条引用（次要旁注）

```html
<section style="border-left: 2px solid #B5412B;padding: 12px 20px;margin: 0 18px 30px;background: #FDFCFA;">
  <p style="font-size: 14px;color: #4A4440;margin: 0;line-height: 1.9;text-align: justify;">
    <span leaf="">旁注或补充说明占位，朱红竖线划定左边界。</span>
  </p>
</section>
```

### 8c. 暖灰轻量旁注

```html
<section style="border-left: 1px solid #E0D8D0;padding: 8px 16px;margin: 0 18px 28px;">
  <p style="font-size: 13px;color: #A09890;margin: 0;line-height: 1.9;text-align: justify;">
    <span leaf="">极轻量旁注占位。</span>
  </p>
</section>
```

---

## 组件 9 提示块（朱红竖条 + 小标签）

```html
<section style="margin: 0 18px 32px;padding: 18px 20px;border-left: 3px solid #B5412B;">
  <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 10px;color: #B5412B;font-weight: 600;letter-spacing: 3px;margin: 0 0 8px;">
    <span leaf="">按 · 语</span>
  </p>
  <p style="font-size: 14px;color: #4A4440;margin: 0;line-height: 1.9;">
    <span leaf="">重要提示或核心结论占位。</span>
  </p>
</section>
```

---

## 组件 10 图片容器

```html
<section style="margin: 0 18px 10px;border: 1px solid #E0D8D0;">
  <section style="margin: 0;overflow: hidden;">
    <span leaf=""><img src="图片URL" style="max-width: 100%;display: block;"></span>
  </section>
</section>
```

图片 + 说明文字：

```html
<section style="margin: 0 18px 8px;border: 1px solid #E0D8D0;">
  <section style="margin: 0;overflow: hidden;">
    <span leaf=""><img src="图片URL" style="max-width: 100%;display: block;"></span>
  </section>
</section>
<p style="font-size: 12px;color: #A09890;text-align: center;margin: 8px 18px 32px;letter-spacing: 1px;">
  <span leaf="">— 图说占位</span>
</p>
```

---

## 组件 11 加粗结论段落

```html
<p style="margin-bottom: 26px;font-size: 15px;line-height: 1.9;text-align: justify;font-weight: 600;color: #2A2420;padding: 0 18px;letter-spacing: 0.5px;">
  <span leaf="">加粗的结论性短句占位，字色加深至深褐墨。</span>
</p>
```

结合荧光笔变体：

```html
<p style="margin-bottom: 26px;font-size: 15px;line-height: 1.9;text-align: justify;font-weight: 600;color: #2A2420;padding: 0 18px;letter-spacing: 0.5px;">
  <span style="background: linear-gradient(180deg, transparent 60%, #F0E0DA 60%);"><span leaf="">浅朱红荧光笔结论句占位。</span></span>
</p>
```

---

## 组件 12 数据/要点卡片组

### 两列版（朱红顶线 + 暖灰底线）

```html
<section style="display: flex;margin: 0 18px 32px;">
  <section style="flex: 1;border-top: 2px solid #B5412B;border-bottom: 1px solid #E0D8D0;padding: 24px 16px;margin-right: 12px;text-align: center;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 32px;font-weight: 700;color: #B5412B;margin: 0 0 8px;line-height: 1;"><span leaf="">96%</span></p>
    <p style="font-size: 11px;color: #A09890;margin: 0;letter-spacing: 1px;"><span leaf="">数据说明占位</span></p>
  </section>
  <section style="flex: 1;border-top: 2px solid #B5412B;border-bottom: 1px solid #E0D8D0;padding: 24px 16px;text-align: center;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 32px;font-weight: 700;color: #B5412B;margin: 0 0 8px;line-height: 1;"><span leaf="">4.8</span></p>
    <p style="font-size: 11px;color: #A09890;margin: 0;letter-spacing: 1px;"><span leaf="">数据说明占位</span></p>
  </section>
</section>
```

### 要点列表版

```html
<section style="margin: 0 18px 32px;border-top: 2px solid #B5412B;">
  <section style="display: flex;align-items: baseline;padding: 16px 0;border-bottom: 1px solid #E0D8D0;">
    <span style="display: inline-block;width: 20px;height: 20px;border: 1px solid #B5412B;text-align: center;line-height: 18px;font-family: 'Noto Serif SC', Georgia, serif;font-size: 10px;color: #B5412B;font-weight: 600;margin-right: 12px;"><span leaf="">壹</span></span>
    <p style="font-size: 14px;color: #4A4440;margin: 0;line-height: 1.8;flex: 1;"><span leaf="">要点占位内容</span></p>
  </section>
  <section style="display: flex;align-items: baseline;padding: 16px 0;border-bottom: 1px solid #E0D8D0;">
    <span style="display: inline-block;width: 20px;height: 20px;border: 1px solid #B5412B;text-align: center;line-height: 18px;font-family: 'Noto Serif SC', Georgia, serif;font-size: 10px;color: #B5412B;font-weight: 600;margin-right: 12px;"><span leaf="">贰</span></span>
    <p style="font-size: 14px;color: #4A4440;margin: 0;line-height: 1.8;flex: 1;"><span leaf="">要点占位内容</span></p>
  </section>
  <section style="display: flex;align-items: baseline;padding: 16px 0;border-bottom: 1px solid #E0D8D0;">
    <span style="display: inline-block;width: 20px;height: 20px;border: 1px solid #B5412B;text-align: center;line-height: 18px;font-family: 'Noto Serif SC', Georgia, serif;font-size: 10px;color: #B5412B;font-weight: 600;margin-right: 12px;"><span leaf="">叁</span></span>
    <p style="font-size: 14px;color: #4A4440;margin: 0;line-height: 1.8;flex: 1;"><span leaf="">要点占位内容</span></p>
  </section>
</section>
```

---

## 组件 13 标签胶囊

### 浅朱灰底深字（默认）

```html
<span style="display: inline-block;background: #F5EDE8;color: #7A3A2A;font-size: 11px;font-weight: 600;padding: 2px 10px;border-radius: 1px;margin-right: 6px;letter-spacing: 0.5px;"><span leaf="">标签名</span></span>
```

### 朱红描边（轻量）

```html
<span style="display: inline-block;border: 1px solid #D4A69A;color: #B5412B;font-size: 11px;font-weight: 500;padding: 2px 10px;border-radius: 1px;margin-right: 6px;letter-spacing: 0.5px;"><span leaf="">标签名</span></span>
```

---

## 组件 14 END 结尾分割线（双印章落款）

> 居中一枚朱红印章方框「完」字，左右各一条朱红渐隐线。

```html
<section style="padding: 0 18px;">
  <section style="text-align: center;margin: 52px 0 40px;">
    <section style="display: flex;align-items: center;justify-content: center;">
      <span style="height: 1px;width: 48px;background: linear-gradient(90deg, transparent, #D4A69A);margin-right: 16px;"></span>
      <span style="display: inline-block;width: 28px;height: 28px;border: 2px solid #B5412B;text-align: center;line-height: 26px;font-family: 'Noto Serif SC', Georgia, serif;font-size: 12px;color: #B5412B;font-weight: 700;"><span leaf="">完</span></span>
      <span style="height: 1px;width: 48px;background: linear-gradient(90deg, #D4A69A, transparent);margin-left: 16px;"></span>
    </section>
  </section>
</section>
```

---

## 组件 15 尾部作者签名区

```html
<section style="padding: 0 18px 44px;">
  <p style="margin-bottom: 26px;font-size: 15px;line-height: 1.9;text-align: justify;color: #4A4440;letter-spacing: 0.5px;">
    <span leaf="">我是 {{作者名}}，{{一句话简介占位}}。</span>
  </p>
  <p style="margin-bottom: 26px;font-size: 15px;line-height: 1.9;text-align: justify;color: #4A4440;letter-spacing: 0.5px;">
    <span leaf="">如果你觉得今天这篇有收获，欢迎</span>
    <strong style="color: #B5412B;"><span leaf="">点赞、在看、转发</span></strong>
    <span leaf="">三连，我们下篇见。</span>
  </p>
</section>
```

---

## 组件 16 印章式强调标记（全篇 ≤3 处）

> 朱红方框包裹文字，模拟篆刻印章。

```html
<span style="display: inline-block;border: 1.5px solid #B5412B;color: #B5412B;font-size: 12px;font-weight: 600;padding: 2px 8px;letter-spacing: 1px;"><span leaf="">印章标记</span></span>
```

---

## 组件 17 步骤编号标签

```html
<section style="display: flex;align-items: flex-start;margin: 0 18px 24px;">
  <span style="display: inline-block;width: 28px;height: 28px;border: 1.5px solid #B5412B;text-align: center;line-height: 26px;font-family: 'Noto Serif SC', Georgia, serif;font-size: 13px;color: #B5412B;font-weight: 700;"><span leaf="">壹</span></span>
  <section style="flex: 1;padding-left: 14px;">
    <p style="font-size: 15px;color: #2A2420;margin: 0 0 8px;font-weight: 600;line-height: 1.8;"><span leaf="">步骤标题占位</span></p>
    <p style="font-size: 14px;color: #4A4440;margin: 0;line-height: 1.9;"><span leaf="">步骤说明占位。</span></p>
  </section>
</section>
```

---

## 组件 18 代码块

```html
<section style="margin: 0 18px 32px;padding: 20px;background: #F5EDE8;border-left: 3px solid #B5412B;">
  <p style="font-family: 'Menlo', 'Monaco', 'Courier New', monospace;font-size: 13px;color: #4A4440;margin: 0;line-height: 1.8;word-break: break-all;">
    <span leaf="">代码内容占位</span>
  </p>
</section>
```

---

## 组件 19 行内代码

```html
<span style="background: #F5EDE8;color: #7A3A2A;padding: 2px 6px;border-radius: 1px;font-family: 'Menlo', 'Monaco', 'Courier New', monospace;font-size: 13px;"><span leaf="">code</span></span>
```

---

## 组件 20 无序列表

```html
<section style="padding: 0 18px;margin-bottom: 26px;">
  <section style="display: flex;align-items: flex-start;margin-bottom: 12px;">
    <span style="color: #B5412B;margin-right: 10px;font-size: 8px;line-height: 1.9;padding-top: 6px;"><span leaf="">◆</span></span>
    <p style="font-size: 15px;color: #4A4440;margin: 0;line-height: 1.9;flex: 1;"><span leaf="">列表项占位内容</span></p>
  </section>
  <section style="display: flex;align-items: flex-start;margin-bottom: 12px;">
    <span style="color: #B5412B;margin-right: 10px;font-size: 8px;line-height: 1.9;padding-top: 6px;"><span leaf="">◆</span></span>
    <p style="font-size: 15px;color: #4A4440;margin: 0;line-height: 1.9;flex: 1;"><span leaf="">列表项占位内容</span></p>
  </section>
</section>
```

---

## 组件 21 有序列表

```html
<section style="padding: 0 18px;margin-bottom: 26px;">
  <section style="display: flex;align-items: flex-start;margin-bottom: 12px;">
    <span style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 13px;color: #B5412B;font-weight: 600;margin-right: 10px;min-width: 20px;"><span leaf="">一、</span></span>
    <p style="font-size: 15px;color: #4A4440;margin: 0;line-height: 1.9;flex: 1;"><span leaf="">列表项占位内容</span></p>
  </section>
  <section style="display: flex;align-items: flex-start;margin-bottom: 12px;">
    <span style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 13px;color: #B5412B;font-weight: 600;margin-right: 10px;min-width: 20px;"><span leaf="">二、</span></span>
    <p style="font-size: 15px;color: #4A4440;margin: 0;line-height: 1.9;flex: 1;"><span leaf="">列表项占位内容</span></p>
  </section>
</section>
```

---

## 组件 22 对比卡片

```html
<section style="display: flex;margin: 0 18px 32px;">
  <section style="flex: 1;border-top: 2px solid #B5412B;border-bottom: 1px solid #E0D8D0;padding: 20px 16px 20px 0;margin-right: 12px;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 11px;color: #B5412B;margin: 0 0 8px;letter-spacing: 2px;font-weight: 600;"><span leaf="">正</span></p>
    <p style="font-size: 14px;color: #4A4440;margin: 0;line-height: 1.8;"><span leaf="">正面观点占位</span></p>
  </section>
  <section style="flex: 1;border-top: 2px solid #E0D8D0;border-bottom: 1px solid #E0D8D0;padding: 20px 0 20px 16px;">
    <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 11px;color: #A09890;margin: 0 0 8px;letter-spacing: 2px;font-weight: 600;"><span leaf="">反</span></p>
    <p style="font-size: 14px;color: #4A4440;margin: 0;line-height: 1.8;"><span leaf="">反面观点占位</span></p>
  </section>
</section>
```

---

## 组件 23 FAQ 问答区

```html
<section style="margin: 0 18px 28px;border-bottom: 1px solid #E0D8D0;padding-bottom: 20px;">
  <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 15px;color: #B5412B;font-weight: 600;margin: 0 0 12px;line-height: 1.8;">
    <span leaf="">问：问题占位？</span>
  </p>
  <p style="font-size: 14px;color: #4A4440;margin: 0;line-height: 1.9;">
    <span leaf="">答：回答占位。</span>
  </p>
</section>
```

---

## 组件 24 CTA 行动呼吁（印章式号召）

```html
<section style="margin: 36px 18px;padding: 28px 24px;border: 2px solid #B5412B;text-align: center;background: #FDFCFA;">
  <p style="font-family: 'Noto Serif SC', Georgia, serif;font-size: 16px;color: #2A2420;font-weight: 600;margin: 0 0 8px;letter-spacing: 0.8px;">
    <span leaf="">行动呼吁标题占位</span>
  </p>
  <p style="font-size: 13px;color: #A09890;margin: 0;letter-spacing: 0.5px;">
    <span leaf="">补充说明占位</span>
  </p>
</section>
```

---

## 组件 25 朱红短横装饰分隔

> 居中一条短朱红线，用于段落间需要轻度分隔时。

```html
<section style="text-align: center;margin: 36px 0;">
  <span style="display: inline-block;width: 40px;height: 2px;background: #B5412B;"></span>
</section>
```

---

## 完整文章模板骨架

```html
<section style="max-width: 677px;margin: 0 auto;background: #FDFCFA;font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;color: #4A4440;line-height: 1.9;letter-spacing: 0.5px;overflow-x: hidden;">

  <!-- 1. 开头引言卡片（朱红印框 + 衬线大字 + 小印章落款） -->
  <!-- 组件 2 -->

  <!-- 2. 前言正文 -->
  <section style="padding: 0 0 20px;">
    <!-- 组件 6 正文段落 × N -->
  </section>

  <!-- 3. 目录导读 -->
  <!-- 组件 3 朱线目录（朱红顶线 + 壹贰叁编号） -->

  <!-- 4. 章节分割线 -->
  <!-- 组件 4 朱红渐隐线 -->

  <!-- 5. 第一章 -->
  <!-- 组件 5（朱红竖线 + 印章编号壹 + 衬线大标题） -->
  <!--   组件 6 正文 + 组件 7 高亮 + 组件 8 引用 + 组件 9 提示 + 组件 10 图片 -->

  <!-- 6. 章节分割线 -->

  <!-- 7. 第二章 -->
  <!-- 组件 5（贰） -->

  <!-- ... 更多章节 ... -->

  <!-- 8. 章节分割线 -->

  <!-- 9. 结语章节 -->
  <!-- 组件 5（终 变体） -->

  <!-- 10. 结尾 -->
  <!-- 组件 14（朱红印章「完」） -->

  <!-- 11. 签名 -->
  <!-- 组件 15 -->

</section>
```

---

## 视觉层级设计（3 层递进）

| 层级 | 样式 | 用途 | 频率 |
|------|------|------|------|
| **印章层** | 朱红印框/竖线 `#B5412B` | 章节标题、编号、核心强调 | 结构性使用 |
| **标记层** | 浅朱红下划线 `#D4A69A` | 正文关键词标记 | 每段 1~2 处 |
| **底色层** | 暖灰 `#E0D8D0` + 米白 `#FDFCFA` | 细线分隔、底色 | 贯穿全文 |

**克制原则**：
- 朱红色（`#B5412B`）用于结构性元素（标题竖线、编号印章、END 印章），不用于大面积填充
- 印章方框是本主题标志性元素，但每篇不超过 10 个印章框（含章节编号）
- 背景色始终为温暖米白，不用其他底色块
- 所有圆角 ≤1px，方正是印章的气质

---

## 文章类型 → 组件组合配方

| 文章类型 | 核心组件组合 | 点缀组件 |
|---|---|---|
| 文化评论/国学导读（最佳场景） | 正文 6 + 印框引用 8a + 加粗结论 11 | 印章标记 16 |
| 品牌故事/匠人记 | 正文 6 + 图片 10 + 朱竖条引用 8b | 步骤编号 17 |
| 观点分析/社评 | 正文 6 + 对比卡片 22 + 加粗结论 11 | 数据卡片 12 |
| 产品评测/清单 | 正文 6 + 要点列表 12 + 浅朱标签 7b | 提示块 9 |
| 教程指南 | 正文 6 + 步骤编号 17 + 代码块 18 | 提示块 9 |
| 访谈/人物特稿 | 正文 6 + 朱竖条引用 8b + 印框引用 8a | 暖灰旁注 8c |

所有类型共用：引言卡 2 + 目录 3 + 章节标题 5 + 分割线 4 + END 14 + 签名 15。

---

## Markdown → 朱印雅致排版映射规则

| Markdown 元素 | 对应组件 | 说明 |
|---|---|---|
| `# 标题` | 不使用 | 公众号文章标题在平台设置 |
| `> 引言金句` | 组件 2 朱红印框引言卡 | 衬线大字 + 小印章落款 |
| `## 章节标题` | 组件 5 章节标题 | 朱红竖线 + 印章编号 + 衬线标题，结语用「终」 |
| 普通段落 | 组件 6 正文段落 | 标记关键词下划线 |
| `**加粗文字**` | 组件 7a 普通加粗（默认）或朱红加粗（锚点） | 普通加粗为主 |
| `==高亮文字==` | 组件 7b 浅朱灰底深字标签 | 核心概念 |
| `<u>下划线</u>` | 组件 7d 浅朱红下划线 | 1.5px `#D4A69A` |
| `~~荧光笔~~` | 组件 7e 极浅朱红荧光笔 | 偶尔用 |
| `> 引用段落`（金句） | 组件 8a 朱红印框引用 | 核心金句 |
| `> 引用段落`（旁注） | 组件 8b 朱红竖条引用 | 补充说明 |
| 极轻量旁注 | 组件 8c 暖灰旁注 | 最轻量 |
| `!> 提示文字` | 组件 9 提示块 | 朱红竖条 +「按语」 |
| `![](图片)` | 组件 10 图片容器 | 暖灰线框 |
| 数据展示 | 组件 12 数据卡片组 | 朱红顶线 + 衬线大字 |
| 要点列表 | 组件 12 要点列表版 | 印章编号 + 暖灰线分隔 |
| 行内标签 | 组件 13 标签胶囊 | 浅朱灰底为默认 |
| `---` | 组件 4 章节分割线 | 朱红渐隐线 + 64px 留白 |
| 文末 | 组件 14 + 15 | 朱红印章「完」+ 签名 |
