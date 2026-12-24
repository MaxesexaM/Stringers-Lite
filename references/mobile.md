# 本地设计参考

## 从任务决定布局
- 行程和日程：顶部日期选择，下方按时间排列，待定项单独列出。保留每天滚动位置。切换日期时同步更新读屏选中状态，防止上一个日期的迟到结果覆盖当前内容。
- 预算和记录：总额与币种同排，分类明细按金额右对齐，数字使用等宽数字。不同币种无汇率时分列。编辑后可撤销。
- 浏览和收藏：内容图配短标题，筛选条件可清除，返回后恢复位置。无图时用文字列表。空状态给出第一次操作。
- 新建项目可从暖纸色（#FAF7F2、正文 #26231F、强调 #913F2C）或冷灰色（#F5F7FA、正文 #172334、强调 #155683）起步。正文 16–17，标题 24–28，间距 4/8/12/16/24，按平台缩放。集中定义语义颜色，深色重新校验。

## 按操作选动效
- 按压：80ms 缩至 0.98，松开 140ms 复位，取消手势也复位。
- 日期切换：选中标记 180ms ease-out，内容淡入 120ms，连续点击以最后一次为准。
- 底部面板：跟手拖动，释放后 220ms 回落或关闭。提供可点击关闭及焦点返回。未保存输入保留草稿。
- 减少动态效果时取消位移、弹跳与缩放，立即更新或短淡入。用颜色之外的文字或形状同步表达状态。
- SwiftUI 用局部状态驱动，读取 accessibilityReduceMotion。React Native 复用现有动画设施。网页使用 prefers-reduced-motion。优先透明度和变换，避免每帧重排。

## Adapted craft checks


1. **Product over skin.** Layout follows the product's real structure (a list stays scannable, a form stays clear, a dashboard stays legible). Never drop real features or invent fake stats/badges just to make a screenshot look fuller.
2. **Token discipline.** Pull every color, surface, radius, and type style from the centralized theme file derived from `DESIGN.md` — no ad-hoc hexes scattered across views. Support both light and dark coherently when the app supports both appearances.
3. **Mobile boundaries.** Respect safe areas for headers, tab bars, bottom CTAs (`.safeAreaInset` / `useSafeAreaInsets`), and keyboard avoidance. Ensure scrollable content never hides behind pinned bars. Touch targets ≥ 44×44pt (iOS) / ≥ 48×48dp (Android). Text must never clip, overlap, or break mid-word.

4. 正文与次要文字对比度至少 4.5:1，大字和关键图标至少 3:1。图标线宽一致。检查键盘弹出后能否提交和取消。
5. 避免层层套卡、装饰性指标、虚假倒计时和评价。用真实任务验证主操作是否可发现。
