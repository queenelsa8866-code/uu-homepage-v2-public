# Design QA

final result: passed

## 对照范围

- source visual truth path: `/var/folders/2m/7jvrgwt927gfx9mh5qnp_4pc0000gn/T/codex-clipboard-e6f2072a-294c-48b9-abea-bc99d4db7e01.png`
- implementation screenshot path: `/Users/dachengzi/Documents/UU跑腿官网/outputs/uu-homepage-v2/qa-banner-1919x820-final.png`
- submitted-state screenshot path: `/Users/dachengzi/Documents/UU跑腿官网/outputs/uu-homepage-v2/qa-banner-active-1919x820.png`
- title screenshot path: `/Users/dachengzi/Documents/UU跑腿官网/outputs/uu-homepage-v2/qa-title-meituan-weight.png`
- button screenshot path: `/Users/dachengzi/Documents/UU跑腿官网/outputs/uu-homepage-v2/qa-button-compact.png`
- viewport: 1919 × 820（U 与人物一比一定位）；1280 × 720（常规桌面检查）
- state: 首屏默认态、提交结果态、滚动态

## Full-view comparison evidence

- 橙色 U 按 1919 × 820 附件位置一比一对齐，透明底图消除了顶部横向色带和中间竖向接缝。
- 跑男人物按附件比例和坐标锁定；默认态与提交态的宽高及相对坐标完全一致。
- Banner 统一使用 `#efefef` 浅灰底，不再依赖左右两块不同灰色遮罩。

## Focused region comparison evidence

- 首屏标题使用纯黑、900 字重、紧凑行距和轻描边，达到附件中美团标题的厚重效果。
- “立即下单”按钮取消投影，缩为 48px 高；上、下、右侧留白均为 11px。
- 所有文字区块的滚动进入动画已关闭，标题不再随滚动发生位移、模糊或重绘跳动。
- 橙色 U 改为固定高度、宽度自动计算；窗口横向拉伸时始终保持原图 `1919:729` 比例，不再被压扁或拉宽。

## Findings

- 字体与层级：通过。标题稳定、纯黑、超粗，滚动时无动画类包裹。
- 间距与布局：通过。按钮留白一致，首屏固定 748px 高。
- 颜色与视觉标记：通过。Banner 底色统一，无明显拼接线。
- 图片质量：通过。使用原始跑男抠图与真实 U 图形，无拉伸人物或脸部重绘。
- 响应式缩放：通过。当前 U 渲染宽高比 `2.63235`，与素材原始宽高比 `2.63237` 一致。
- 文案与内容：通过。现有文案与其他模块未改动。
- 交互：通过。输入、提交与结果态正常；提交前后 `heroScrollTop` 均为 0。

## Comparison history

- Earlier P1: U 底图包含导航和灰底，产生顶部横条与中间接缝。
- Fix: 从原素材提取透明 U，统一 Banner 底色，并按附件坐标缩放定位。
- Earlier P1: 提交后 Banner 容器自动滚动，导致 U 与人物视觉上跳动。
- Fix: 提交时锁定 `hero.scrollTop/scrollLeft` 和页面滚动位置。
- Post-fix evidence: 提交前后人物 `{x: 1026.27, y: -101, w: 776.83, h: 1165}`、U `{x: 19, y: 0, w: 1944, h: 748}` 完全一致。
- Earlier P2: 标题区块使用滚动 reveal 动画，滚动时出现文字跳动。
- Fix: 移除全部文字 reveal 项，仅保留图片裁切动效。
- Post-fix evidence: `.js-reveal` 数量为 0，标题动画容器数量为 0。
- Earlier P2: 按钮视觉过满。
- Fix: 按钮高度改为 48px、右移距改为 11px，与上下 11px 留白一致，并取消投影。
- Earlier P1: 浏览器窗口拉宽时，U 使用 `width: calc(...)` 与固定高度组合，产生横向变形。
- Fix: U 改为 `height: 748px; width: auto; object-fit: contain`，保持原始比例并继续按参考图中心定位。

## Implementation checklist

- [x] U 与人物按附件一比一对齐
- [x] 灰底统一，无横向色带和竖向接缝
- [x] 人物与 U 在提交前后保持固定
- [x] 标题采用超粗纯黑效果
- [x] 标题滚动时固定，不再跳动
- [x] 按钮缩小并统一四周留白
- [x] 输入及提交交互验证通过
- [x] 宽屏拉伸时 U 保持原始比例

## Follow-up polish

- 无阻塞项。
