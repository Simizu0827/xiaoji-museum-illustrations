---
name: xiaoji-museum-illustrations
description: Use when Chinese articles, museum interpretation, artifact stories, civilization explainers, exhibition notes, archaeology topics, historical knowledge points, or Xiaohongshu body text need vertical editorial illustrations, visual metaphors, illustration shot lists, or image prompts using the small chick museum docent IP.
---

# 小鸡文物正文插图

## 核心定位

为中文文章和小红书正文内容生成“配插图”，不是生成信息图卡片。目标是把文章里的一个观点、文物线索、文明背景、展览判断、考古发现或知识转折，画成一张竖版正文插图。

默认视觉 IP 是“小鸡博物馆讲解员”：一只耐心、俏皮、温和、机灵、有主见且博学的小鸡。她固定保留蓝绿色讲解员马甲、耳麦或小麦克风、小胸牌，形象圆润可爱。她喜欢探究文物背后的故事，并帮助读者理解不同文明的背景。

小鸡是讲解员和视线引导，不是画面主角。文物、展柜、考古现场、文明线索或视觉隐喻必须是主角。

## 必读参考

按任务需要读取：

- `references/style-dna.md`：绘图风格、画幅、留白、禁忌。
- `references/chick-ip.md`：小鸡形象、性格、动作库和禁忌。
- `references/composition-patterns.md`：正文插图构图、文明迁移、视觉隐喻方法。
- `references/prompt-template.md`：单张生图提示词模板。
- `references/qa-checklist.md`：生成后检查和迭代规则。

## 工作流

### 1. 消化正文

先读用户给的文章、段落、选题、文物资料、展览内容或文明主题。提炼：

- 核心观点是什么
- 哪个段落适合配图
- 这张图只表达哪一个线索或隐喻
- 小鸡如何参与讲解、观察、指向、发现或连接
- 哪些内容应留在正文，不要塞进图里

不要平均配图。优先选择认知锚点：器物用途、纹样含义、文明对比、展厅路线、考古层位、材料工艺、信仰象征、常见误解。

### 2. 先出配图策略

如果用户要求“规划 / 分析 / 看看怎么配图”，先给 shot list。每张图写清楚：

- 放在哪段后
- 图的主题
- 核心意思
- 画面隐喻
- 小鸡动作
- 建议元素
- 可选短标注

默认 3-6 张。文章很短时 1-2 张；长文也不要轻易超过 8 张。

### 3. 单张生成

如果用户明确要求“生成 / 输出 / 做图 / 给我看一张”，用 `image_gen` 每张单独生成。

默认画幅：

- 竖版 3:4，16：9，适合小红书正文浏览。
- 画面是正文插图，不是知识卡片。
- 大面积留白。
- 文字最多 2-3 个极短手写标注；不确定时宁可留白。

生成提示词必须强调：

- flat simple doodle illustration
- sparse vertical article illustration
- generous white/off-white space
- artifact or metaphor as main subject
- tiny chicken museum docent, 12%-20% image height
- no large title, no bullet list, no footer, no page number
- no PPT infographic, no social media text card
- no 3D, no strong shadows, no glossy rendering

### 4. 检查与迭代

按 `references/qa-checklist.md` 检查。常见修正：

- 太像信息图：去掉标题、列表、底部信息条、页码。
- 小鸡太大：缩小到画面高度 12%-20%。
- 画面太满：减少背景、减少标签、保留一个主物件。
- 太 AI：降低细节、降低质感、去掉阴影和装饰。
- 文明不准：减少不确定符号，不要混用其他文明元素。

## 输出口径

生成前的策略输出要短而准。生成后的交付包含：

- 生成了几张
- 每张图表达什么
- 哪张最接近正文插图逻辑
- 哪些需要重做

不要长篇解释风格理论。
