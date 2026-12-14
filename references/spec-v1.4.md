# 奈势AI 品牌规范 v3.0 · 设计 Token v1.4.0

颜色依据 2026 年 12 月 14 日提供的《奈势AI-logo.svg》。12 个色块来自画板，新增的用途说明为建议。组件读语义变量，跨端交付使用 `assets/tokens/tokens.json` 和同名 CSS。字标与图形标直接使用官方 SVG，角色使用眨眼比耶、左臂抱平板的新版小奈及相应动作原件。

[网页、App 与小程序演示](https://brand.nexai.link/assets/brand-v3/product/index.html) · [品牌颜色](03-color.md) · [对比度](contrast-report.md) · [Astryx 映射](astryx-mapping.md)

## 原始色与用途

| 原始变量 | 值 | 用途 |
| --- | --- | --- |
| `--nx-mist` | #EDE9FF | 雾紫 |
| `--nx-lavender` | #BAA9FF | 薰衣草紫 |
| `--nx-purple-deep` | #2C1B45 | 深紫 |
| `--nx-midnight` | #15072C | 夜紫 |
| `--nx-surface` | #F6F6F8 | 浅灰 |
| `--nx-gray-light` | #C8C8CC | 银灰 |
| `--nx-gray` | #6E6E73 | 中灰 |
| `--nx-ink` | #262626 | 墨黑 |
| `--nx-coral` | #FF604A | 珊瑚橙 · 重点提示 |
| `--nx-sky` | #4DBFFF | 天蓝 · 延展点缀 |
| `--nx-lime` | #4DFF73 | 鲜绿 · 延展点缀 |
| `--nx-purple` | #6857E7 | 奈势紫 · 主色 |
| `--nx-white` | #FFFFFF | 白 |
| `--nx-success` | #08755F | 成功绿（仅产品界面状态） |
| `--nx-warning` | #B45F06 | 警示（仅产品界面状态） |
| `--nx-danger` | #B42318 | 危险红（仅产品界面状态） |

前 12 项是画板色块，白色用于画布与反白字标，成功、警示、错误是产品功能色。新天蓝和鲜绿只作品牌延展点缀，一张画面选择一个重点。渐变 #7417FF 20% → #FE6702 100% 仅在 Logo 图形标内，#150226 仅为 Logo 深底样板的背景。夜紫 #15072C 与样板背景可用渐变图形配白字标，深紫 #2C1B45 与奈势紫 #6857E7 上用全白标。

## 模式和操作

未指定模式时跟随系统偏好。根元素使用 `data-theme="light"` 或 `data-theme="dark"` 固定模式。品牌站保存在 `localStorage` 的 `nx-theme` 中，页面首屏渲染前应用。深色 UI 页面使用墨黑，品牌主视觉可选择夜紫或深紫。首选 MiSans 400 与 600，应用自行加载字体。

正文对比度至少 4.5∶1。大字、图标和控件边界至少 3∶1。雾紫底上中灰 4.27∶1、奈势紫 4.31∶1，正文请使用 `--nx-color-on-accent-muted`。亮色表面上的珊瑚橙需要搭配明确的墨黑文字。深色模式的纯图形选中态用 `--nx-color-border-accent`。不能只靠色相表达状态或结果。

奈势紫主按钮配白字。悬停使用 #5F4AD4，按下使用 #5743B7。强调或破坏性按钮配墨黑字，常态、悬停、按下分别为 #FF604A、#FA5B46、#F75742，文字对比度分别为 5.06、4.79、4.60。错误提示仍使用错误语义色，并配图标和文字。

## 使用方式

1. 原始变量保留品牌色。设计师和主题维护人员可直接检查 `--nx-purple` 等原值。
2. Astryx `astryx-oklch-v1` 生成两种模式的色阶。浅色按 `--nx-<family>-<stop>`，深色按 `--nx-<family>-dk-<stop>` 命名。5 到 95 每隔 5 一档，共 19 档，0 和 100 为计算用端点。
3. 开发组件首选 `--nx-color-*`。迁移中保留旧版全部 432 个变量名，现有 437 个变量名。不同主题内覆盖语义值时需测试嵌套模式。

### CSS

```css
.surface { background: var(--nx-color-background-brand); color: var(--nx-color-on-accent-muted); }
.primary { background: var(--nx-color-accent); color: var(--nx-color-on-accent); }
.primary:hover { background: var(--nx-color-accent-hover); }
.primary:active { background: var(--nx-color-accent-pressed); }
```

### Astryx 与 Android

包名 `@nexai/theme-nexai`，版本 1.4.0。依赖 `@astryxdesign/core` 0.7.15 和 React 19 或更高版本。通过本地归档安装。

```bash
pnpm add ./assets/theme/nexai-theme-nexai-1.4.0.tgz @astryxdesign/core@0.7.15
```

```tsx
import {Theme} from '@astryxdesign/core/theme'
import {nexaiTheme} from '@nexai/theme-nexai/built'
import '@nexai/theme-nexai/theme.css'

<Theme theme={nexaiTheme} mode="system"><App /></Theme>
```

核心 211 项中映射 179 项，另 32 项分类色保留 Astryx 默认值。奈势本地 47 项的命名保持不变。Android 使用 `assets/android/nexai-android-colors-v1.4.0.zip` 内的 `android/res/values/` 与 `android/res/values-night/`。两套各有 85 项界面色，业务层读取 `nx_color_*`。

## 85 个颜色语义

### 背景

| 语义变量 | 浅色 | 深色 | 说明 |
| --- | --- | --- | --- |
| `--nx-color-background-body` | #F6F6F8 | #262626 | 页面底（最底层） |
| `--nx-color-background-surface` | #FFFFFF | #262626 | 主画布、导航、与页面同层的大面板 |
| `--nx-color-background-card` | #FFFFFF | #313030 | 卡片、列表容器（比页面高一层） |
| `--nx-color-background-popover` | #FFFFFF | #3D3C3C | 菜单、弹窗、浮层（最高层） |
| `--nx-color-background-muted` | #F6F6F8 | #1B1B1B | 卡片内的次级分区、代码块、输入框静止底 |
| `--nx-color-background-inverted` | #262626 | #F6F6F8 | 反相块（toast 等） |
| `--nx-color-background-error-inverted` | #B42318 | #B42318 | 反相面上的错误填充（错误 Toast 底）。浅/深都用 #B42318，配 #F6F6F8 字 |
| `--nx-color-background-brand` | #EDE9FF | #2C1B45 | 品牌浅底面板。深色模式为深紫。 |
| `--nx-color-background-emphasized` | #2C1B45 | #2C1B45 | 深紫强调色块 · 封面、Hero、数据大字块 |

### 文字

| 语义变量 | 浅色 | 深色 | 说明 |
| --- | --- | --- | --- |
| `--nx-color-text-primary` | #262626 | #F6F6F8 | 标题、正文 |
| `--nx-color-text-secondary` | #6E6E73 | #BABABE | 说明与元信息。雾紫表面请选 on-accent-muted。 |
| `--nx-color-text-disabled` | #A0A0A5 | #7B7B7F | 不可用文字（豁免对比度，须配合其他不可用提示） |
| `--nx-color-text-accent` | #6857E7 | #BAA9FF | 链接与品牌文字。浅色模式下用在白色和浅灰底，雾紫底正文请选 on-accent-muted。 |
| `--nx-color-on-dark` | #FFFFFF | #FFFFFF | 深色面（深紫块、墨黑块、图片）上的文字 |
| `--nx-color-on-light` | #262626 | #262626 | 浅色面（薰衣草、珊瑚橙、白图）上的文字 |
| `--nx-color-on-emphasized-secondary` | #BAA9FF | #BAA9FF | 深紫色块上的副标题/强调字 |
| `--nx-color-text-highlight` | #FF604A | #FF604A | 珊瑚橙字 · 浅色下仅装饰（<3:1），深色下可作大字。每版一处 |

### 图标

| 语义变量 | 浅色 | 深色 | 说明 |
| --- | --- | --- | --- |
| `--nx-color-icon-primary` | #262626 | #F6F6F8 | 图标 |
| `--nx-color-icon-secondary` | #6E6E73 | #BABABE | 图标 |
| `--nx-color-icon-disabled` | #A0A0A5 | #7B7B7F | 图标 |
| `--nx-color-icon-accent` | #6857E7 | #BAA9FF | 图标 |

### 边框

| 语义变量 | 浅色 | 深色 | 说明 |
| --- | --- | --- | --- |
| `--nx-color-border` | #E7E7EA | rgba(246, 246, 248, 0.10) | 分隔线、卡片描边（装饰性） |
| `--nx-color-border-emphasized` | #87878C | #939398 | 控件边界 · 输入框、复选框（≥3:1） |
| `--nx-color-border-accent` | #6857E7 | #BAA9FF | 选中描边。深色下的纯图形选中态 |

### 主行动

| 语义变量 | 浅色 | 深色 | 说明 |
| --- | --- | --- | --- |
| `--nx-color-accent` | #6857E7 | #6857E7 | 主按钮、选中、开关。每个操作组只有一个 |
| `--nx-color-on-accent` | #FFFFFF | #FFFFFF | 主行动 |
| `--nx-color-accent-muted` | #EDE9FF | #2C1B45 | 选中底、品牌标签底 |
| `--nx-color-on-accent-muted` | #2C1B45 | #BAA9FF | 选中底上的文字 |
| `--nx-color-accent-hover` | #5F4AD4 | #5F4AD4 | 主行动悬停（Astryx 用 overlay 叠加实现，见映射表） |
| `--nx-color-accent-pressed` | #5743B7 | #5743B7 | 主行动按下 |
| `--nx-color-accent-muted-hover` | #DCD5FF | #392766 | 浅底悬停 |

### 强调

| 语义变量 | 浅色 | 深色 | 说明 |
| --- | --- | --- | --- |
| `--nx-color-highlight` | #FF604A | #FF604A | 珊瑚橙填充 · 截止、限时、增长。每版一处 |
| `--nx-color-on-highlight` | #262626 | #262626 | 珊瑚橙上的文字 · 必须墨黑（白字仅 2.98:1） |
| `--nx-color-highlight-pressed` | #EF4F3B | #ED523C | 强调 |
| `--nx-color-highlight-muted` | #FFECE8 | #4D302C | 珊瑚橙浅底提示条 |
| `--nx-color-on-highlight-muted` | #262626 | #F6F6F8 | 珊瑚浅底上的文字（配珊瑚圆点） |

### 危险按钮

| 语义变量 | 浅色 | 深色 | 说明 |
| --- | --- | --- | --- |
| `--nx-color-button-danger` | #FF604A | #FF604A | 破坏性/强调按钮填充 · 奈势标准珊瑚橙 #FF604A。白字仅 2.98:1，必须配墨黑字（5.06:1）。不改全局 --color-error，以免影响 Toast 与状态色。浅色与深色相同。 |
| `--nx-color-on-button-danger` | #262626 | #262626 | 危险按钮上的文字与图标 · 品牌墨黑 #262626。浅色与深色均 5.06:1。 |
| `--nx-color-button-danger-hover` | #FA5B46 | #FA5B46 | 破坏性按钮悬停色 #FA5B46，与墨黑字对比度 4.79:1。 |
| `--nx-color-button-danger-pressed` | #F75742 | #F75742 | 危险按钮按下 · 沿珊瑚色阶 60→55 再深到 #F75742，配墨黑 4.60:1。浅色与深色相同。 |

### 状态

| 语义变量 | 浅色 | 深色 | 说明 |
| --- | --- | --- | --- |
| `--nx-color-success` | #08755F | #6EBDA6 | success 强填充 |
| `--nx-color-on-success` | #FFFFFF | #262626 | 状态 |
| `--nx-color-success-muted` | #D5FBEE | #2C3F3A | 浅底 |
| `--nx-color-on-success-muted` | #035846 | #99D5C3 | 状态 |
| `--nx-color-text-success` | #08755F | #84C9B4 | 页面/卡片上的状态文字 |
| `--nx-color-icon-success` | #08755F | #84C9B4 | 状态 |
| `--nx-color-border-success` | #08755F | #84C9B4 | 状态 |
| `--nx-color-warning` | #B45F06 | #E89454 | warning 强填充 |
| `--nx-color-on-warning` | #FFFFFF | #262626 | 状态 |
| `--nx-color-warning-muted` | #FFEDE1 | #483628 | 浅底 |
| `--nx-color-on-warning-muted` | #773701 | #FFB37C | 状态 |
| `--nx-color-text-warning` | #A15204 | #F4A468 | 页面/卡片上的状态文字 |
| `--nx-color-icon-warning` | #A15204 | #F4A468 | 状态 |
| `--nx-color-border-warning` | #A15204 | #F4A468 | 状态 |
| `--nx-color-error` | #B42318 | #E8705F | 错误状态强填充。破坏性按钮单独使用 button-danger。 |
| `--nx-color-on-error` | #FFFFFF | #262626 | 状态 |
| `--nx-color-error-muted` | #FFECE8 | #4B3330 | 浅底 |
| `--nx-color-on-error-muted` | #8F0201 | #FFAFA2 | 状态 |
| `--nx-color-text-error` | #B42318 | #F78676 | 页面/卡片上的状态文字 |
| `--nx-color-icon-error` | #B42318 | #F78676 | 状态 |
| `--nx-color-border-error` | #B42318 | #FF9989 | 状态 |
| `--nx-color-info` | #6857E7 | #6857E7 | 信息态复用奈势紫（单色相品牌），必须带图标 |
| `--nx-color-on-info` | #FFFFFF | #FFFFFF | 状态 |
| `--nx-color-info-muted` | #EDE9FF | #2C1B45 | 状态 |
| `--nx-color-on-info-muted` | #2C1B45 | #BAA9FF | 状态 |
| `--nx-color-text-info` | #6857E7 | #BAA9FF | 状态 |
| `--nx-color-icon-info` | #6857E7 | #BAA9FF | 状态 |
| `--nx-color-border-info` | #6857E7 | #BAA9FF | 状态 |

### 交互

| 语义变量 | 浅色 | 深色 | 说明 |
| --- | --- | --- | --- |
| `--nx-color-neutral` | rgba(38, 38, 38, 0.06) | rgba(246, 246, 248, 0.12) | 中性浅填充（次按钮底、中性标签底） |
| `--nx-color-overlay` | rgba(38, 38, 38, 0.40) | rgba(0, 0, 0, 0.56) | 弹窗遮罩 |
| `--nx-color-overlay-hover` | rgba(38, 38, 38, 0.05) | rgba(246, 246, 248, 0.06) | 悬停叠加（叠在原底上，不替换） |
| `--nx-color-overlay-pressed` | rgba(38, 38, 38, 0.09) | rgba(246, 246, 248, 0.10) | 按下叠加 |
| `--nx-color-tint-hover` | #262626 | #F6F6F8 | color-mix 用的悬停基色（Astryx 约定 · 浅色深、深色浅） |
| `--nx-color-tint-brand-hover` | rgba(104, 87, 231, 0.08) | rgba(186, 169, 255, 0.10) | 品牌色悬停叠加（列表项、幽灵按钮） |
| `--nx-color-shadow` | rgba(44, 27, 69, 0.10) | rgba(0, 0, 0, 0.30) | 阴影色（深紫调） |
| `--nx-color-skeleton` | #E7E7EA | #3D3C3C | 骨架屏 |
| `--nx-color-track` | #E7E7EA | #3D3C3C | 进度条/滑轨底 |

### 分类色

| 语义变量 | 浅色 | 深色 | 说明 |
| --- | --- | --- | --- |
| `--nx-color-background-purple` | #EDE9FF | #2C1B45 | 分类色·紫 = 品牌紫 |
| `--nx-color-background-gray` | #E7E7EA | #3D3C3C | 分类色·灰 = 中性灰 |
| `--nx-color-border-purple` | #BAA9FF | #5743B7 | 分类色·紫 = 品牌紫 |
| `--nx-color-border-gray` | #C8C8CC | #575457 | 分类色·灰 = 中性灰 |
| `--nx-color-icon-purple` | #6857E7 | #BAA9FF | 分类色·紫 = 品牌紫 |
| `--nx-color-icon-gray` | #6E6E73 | #BABABE | 分类色·灰 = 中性灰 |
| `--nx-color-text-purple` | #2C1B45 | #BAA9FF | 紫色分类标签上的文字，雾紫底用深紫。 |
| `--nx-color-text-gray` | #636166 | #BABABE | 灰色分类标签上的文字，用中性灰 40 档。 |

## 色阶

品牌色、灰阶和珊瑚橙的中间 19 档均可在 CSS 使用，状态色只在 CSS 输出组件已引用的档位。完整原值表见 JSON。

### 奈势紫 · purple

| 档位 | 浅色 | 深色 |
| --- | --- | --- |
| 5 | #15072C | #15072C |
| 10 | #1F0D39 | #1E0E38 |
| 15 | #24133C | #24143C |
| 20 | #2C1B45 | #2C1B45 |
| 25 | #3A2666 | #392766 |
| 30 | #4C3593 | #4B3593 |
| 35 | #5743B7 | #5743B7 |
| 40 | #5F4AD4 | #5F4AD4 |
| 45 | #6857E7 | #6857E7 |
| 50 | #7564F2 | #7563F1 |
| 55 | #8172F1 | #8072EF |
| 60 | #8C7BF7 | #8B7CF3 |
| 65 | #9783FC | #9685F5 |
| 70 | #A18DFF | #A18FF8 |
| 75 | #AD99FF | #AD9AFC |
| 80 | #BAA9FF | #BAA9FF |
| 85 | #CABEFF | #CABEFF |
| 90 | #DCD5FF | #DCD5FF |
| 95 | #EDE9FF | #EDE9FF |

### 中性灰 · neutral

| 档位 | 浅色 | 深色 |
| --- | --- | --- |
| 5 | #111111 | #111111 |
| 10 | #1B1B1B | #1B1B1B |
| 15 | #262626 | #262626 |
| 20 | #313030 | #313030 |
| 25 | #3D3C3C | #3D3C3C |
| 30 | #4B4848 | #4A4848 |
| 35 | #575457 | #575457 |
| 40 | #636166 | #636265 |
| 45 | #6E6E73 | #6E6E73 |
| 50 | #7A7A80 | #7B7B7F |
| 55 | #87878C | #87878C |
| 60 | #939398 | #939398 |
| 65 | #A0A0A5 | #A0A0A5 |
| 70 | #ADADB1 | #ADADB1 |
| 75 | #BABABF | #BABABE |
| 80 | #C8C8CC | #C8C8CC |
| 85 | #D7D7DA | #D7D7DA |
| 90 | #E7E7EA | #E6E6EA |
| 95 | #F6F6F8 | #F6F6F8 |

### 珊瑚橙 · coral

| 档位 | 浅色 | 深色 |
| --- | --- | --- |
| 5 | #2C0000 | #2B0000 |
| 10 | #3E0000 | #3E0000 |
| 15 | #500000 | #500000 |
| 20 | #620000 | #620000 |
| 25 | #750200 | #730A01 |
| 30 | #880500 | #83160A |
| 35 | #9D0900 | #942315 |
| 40 | #B01B0A | #A72E20 |
| 45 | #C52D1C | #BE3927 |
| 50 | #DB3E2B | #D74531 |
| 55 | #EF4F3B | #ED523C |
| 60 | #FF604A | #FF604A |
| 65 | #FF7A66 | #FF7B66 |
| 70 | #FF8E7C | #FF8F7C |
| 75 | #FFA08F | #FFA08F |
| 80 | #FFB1A3 | #FFB1A3 |
| 85 | #FFC4B9 | #FFC4B9 |
| 90 | #FFD8D1 | #FFD8D1 |
| 95 | #FFECE8 | #FFECE8 |

### 成功绿 · success

| 档位 | 浅色 | 深色 |
| --- | --- | --- |
| 5 | #00160F | #00160F |
| 10 | #00221A | #00221A |
| 15 | #002E23 | #002E23 |
| 20 | #003B2E | #003A2E |
| 25 | #01493A | #004738 |
| 30 | #035846 | #005443 |
| 35 | #066652 | #00614E |
| 40 | #08755F | #006F5A |
| 45 | #08826A | #087D65 |
| 50 | #079074 | #218A72 |
| 55 | #099C7F | #34977E |
| 60 | #2BA88B | #45A48B |
| 65 | #44B498 | #58B199 |
| 70 | #5EC0A5 | #6EBDA6 |
| 75 | #77CCB4 | #84C9B4 |
| 80 | #90D8C2 | #99D5C3 |
| 85 | #A7E3D0 | #AFE1D1 |
| 90 | #BEEFDF | #C4EDE0 |
| 95 | #D5FBEE | #D9F9EE |

### 警示橙 · warning

| 档位 | 浅色 | 深色 |
| --- | --- | --- |
| 5 | #250500 | #250500 |
| 10 | #340E00 | #340E00 |
| 15 | #421700 | #421700 |
| 20 | #511F00 | #511F00 |
| 25 | #632900 | #612800 |
| 30 | #773701 | #723200 |
| 35 | #8C4403 | #823B00 |
| 40 | #A15204 | #934500 |
| 45 | #B45F06 | #A45000 |
| 50 | #C16B06 | #B35D00 |
| 55 | #D07105 | #C16A1A |
| 60 | #DE7803 | #CF782F |
| 65 | #E88225 | #DC8642 |
| 70 | #F28F3E | #E89454 |
| 75 | #FE9F55 | #F4A468 |
| 80 | #FFB37C | #FFB37C |
| 85 | #FFC7A0 | #FFC7A0 |
| 90 | #FFDAC1 | #FFDAC1 |
| 95 | #FFEDE1 | #FFEDE1 |

### 危险红 · error

| 档位 | 浅色 | 深色 |
| --- | --- | --- |
| 5 | #2C0000 | #2B0000 |
| 10 | #3E0000 | #3E0000 |
| 15 | #500000 | #4F0000 |
| 20 | #640000 | #600301 |
| 25 | #790101 | #710D07 |
| 30 | #8F0201 | #821911 |
| 35 | #A2110A | #92251B |
| 40 | #B42318 | #A23126 |
| 45 | #C33226 | #B23E31 |
| 50 | #D14032 | #C14C3D |
| 55 | #DE4E3F | #CF594A |
| 60 | #EA5D4C | #DD6858 |
| 65 | #F66D5B | #EB7766 |
| 70 | #FF806E | #F78676 |
| 75 | #FF9989 | #FF9989 |
| 80 | #FFAFA2 | #FFAFA2 |
| 85 | #FFC4BA | #FFC4BA |
| 90 | #FFD8D1 | #FFD8D1 |
| 95 | #FFECE8 | #FFECE8 |

## 141 个字体、布局、间距、交互与动效变量

### font-family

| 变量 | 默认或浅色 | 深色 | 用途 |
| --- | --- | --- | --- |
| `--nx-font-family-body` | `MiSans, 'PingFang SC', 'Microsoft YaHei', sans-serif` | 同左 | 品牌字体 MiSans |
| `--nx-font-family-heading` | `var(--nx-font-family-body)` | 同左 |  |
| `--nx-font-family-code` | `"JetBrains Mono", "SF Mono", Menlo, Consolas, monospace` | 同左 | 仅代码 |

### font-weight

| 变量 | 默认或浅色 | 深色 | 用途 |
| --- | --- | --- | --- |
| `--nx-font-weight-normal` | `400` | 同左 | 正文 |
| `--nx-font-weight-medium` | `500` | 同左 | 标签、按钮 |
| `--nx-font-weight-semibold` | `600` | 同左 | 默认标题字重 |
| `--nx-font-weight-bold` | `700` | 同左 | 只用于视频字幕、社媒封面等远看场景 |

### font-size

| 变量 | 默认或浅色 | 深色 | 用途 |
| --- | --- | --- | --- |
| `--nx-font-size-2xs` | `0.625rem` | 同左 | 仅英文微标，中文最小 12px |
| `--nx-font-size-xs` | `0.75rem` | 同左 |  |
| `--nx-font-size-sm` | `0.875rem` | 同左 |  |
| `--nx-font-size-base` | `1rem` | 同左 | 正文基准 |
| `--nx-font-size-lg` | `1.25rem` | 同左 |  |
| `--nx-font-size-xl` | `1.5rem` | 同左 |  |
| `--nx-font-size-2xl` | `1.875rem` | 同左 |  |
| `--nx-font-size-3xl` | `2.375rem` | 同左 |  |
| `--nx-font-size-4xl` | `3rem` | 同左 |  |
| `--nx-font-size-5xl` | `3.75rem` | 同左 |  |
| `--nx-font-size-3xs` | `var(--nx-font-size-2xs)` | 同左 | 奈势不用。兼容 Astryx 档位 |
| `--nx-font-size-4xs` | `var(--nx-font-size-2xs)` | 同左 | 奈势不用。兼容 Astryx 档位 |

### text

| 变量 | 默认或浅色 | 深色 | 用途 |
| --- | --- | --- | --- |
| `--nx-text-display-1-size` | `var(--nx-font-size-5xl)` | 同左 | 首屏大标题（桌面。移动端用 3xl） |
| `--nx-text-display-1-weight` | `var(--nx-font-weight-semibold)` | 同左 |  |
| `--nx-text-display-1-leading` | `1.1` | 同左 |  |
| `--nx-text-display-1-tracking` | `-0.02em` | 同左 | 字距（奈势本地。Astryx 无此 token） |
| `--nx-text-display-2-size` | `var(--nx-font-size-4xl)` | 同左 | 区块大标题、封面 |
| `--nx-text-display-2-weight` | `var(--nx-font-weight-semibold)` | 同左 |  |
| `--nx-text-display-2-leading` | `1.15` | 同左 |  |
| `--nx-text-display-2-tracking` | `-0.015em` | 同左 | 字距（奈势本地。Astryx 无此 token） |
| `--nx-text-display-3-size` | `var(--nx-font-size-3xl)` | 同左 | 大数字、引语 |
| `--nx-text-display-3-weight` | `var(--nx-font-weight-semibold)` | 同左 |  |
| `--nx-text-display-3-leading` | `1.2` | 同左 |  |
| `--nx-text-display-3-tracking` | `-0.01em` | 同左 | 字距（奈势本地。Astryx 无此 token） |
| `--nx-text-heading-1-size` | `var(--nx-font-size-3xl)` | 同左 | 页面标题 |
| `--nx-text-heading-1-weight` | `var(--nx-font-weight-semibold)` | 同左 |  |
| `--nx-text-heading-1-leading` | `1.2` | 同左 |  |
| `--nx-text-heading-1-tracking` | `-0.01em` | 同左 | 字距（奈势本地。Astryx 无此 token） |
| `--nx-text-heading-2-size` | `var(--nx-font-size-2xl)` | 同左 | 一级区块标题 |
| `--nx-text-heading-2-weight` | `var(--nx-font-weight-semibold)` | 同左 |  |
| `--nx-text-heading-2-leading` | `1.3` | 同左 |  |
| `--nx-text-heading-2-tracking` | `-0.005em` | 同左 | 字距（奈势本地。Astryx 无此 token） |
| `--nx-text-heading-3-size` | `var(--nx-font-size-xl)` | 同左 | 卡片标题、二级标题 |
| `--nx-text-heading-3-weight` | `var(--nx-font-weight-semibold)` | 同左 |  |
| `--nx-text-heading-3-leading` | `1.35` | 同左 |  |
| `--nx-text-heading-3-tracking` | `0em` | 同左 | 字距（奈势本地。Astryx 无此 token） |
| `--nx-text-heading-4-size` | `var(--nx-font-size-lg)` | 同左 | 小节标题 |
| `--nx-text-heading-4-weight` | `var(--nx-font-weight-semibold)` | 同左 |  |
| `--nx-text-heading-4-leading` | `1.4` | 同左 |  |
| `--nx-text-heading-4-tracking` | `0em` | 同左 | 字距（奈势本地。Astryx 无此 token） |
| `--nx-text-heading-5-size` | `var(--nx-font-size-base)` | 同左 | 列表组标题 |
| `--nx-text-heading-5-weight` | `var(--nx-font-weight-semibold)` | 同左 |  |
| `--nx-text-heading-5-leading` | `1.5` | 同左 |  |
| `--nx-text-heading-5-tracking` | `0em` | 同左 | 字距（奈势本地。Astryx 无此 token） |
| `--nx-text-heading-6-size` | `var(--nx-font-size-sm)` | 同左 | 表头、分组小标题 |
| `--nx-text-heading-6-weight` | `var(--nx-font-weight-semibold)` | 同左 |  |
| `--nx-text-heading-6-leading` | `1.5` | 同左 |  |
| `--nx-text-heading-6-tracking` | `0em` | 同左 | 字距（奈势本地。Astryx 无此 token） |
| `--nx-text-large-size` | `1.125rem` | 同左 | 导语、引言 |
| `--nx-text-large-weight` | `var(--nx-font-weight-normal)` | 同左 |  |
| `--nx-text-large-leading` | `1.7` | 同左 |  |
| `--nx-text-large-tracking` | `0em` | 同左 | 字距（奈势本地。Astryx 无此 token） |
| `--nx-text-body-size` | `var(--nx-font-size-base)` | 同左 | 正文（中文段落） |
| `--nx-text-body-weight` | `var(--nx-font-weight-normal)` | 同左 |  |
| `--nx-text-body-leading` | `1.75` | 同左 |  |
| `--nx-text-body-tracking` | `0em` | 同左 | 字距（奈势本地。Astryx 无此 token） |
| `--nx-text-label-size` | `var(--nx-font-size-sm)` | 同左 | 按钮、表单标签、导航 |
| `--nx-text-label-weight` | `var(--nx-font-weight-medium)` | 同左 |  |
| `--nx-text-label-leading` | `1.4` | 同左 |  |
| `--nx-text-label-tracking` | `0.01em` | 同左 | 字距（奈势本地。Astryx 无此 token） |
| `--nx-text-supporting-size` | `var(--nx-font-size-xs)` | 同左 | 注释、来源、时间戳 |
| `--nx-text-supporting-weight` | `var(--nx-font-weight-normal)` | 同左 |  |
| `--nx-text-supporting-leading` | `1.5` | 同左 |  |
| `--nx-text-supporting-tracking` | `0.01em` | 同左 | 字距（奈势本地。Astryx 无此 token） |
| `--nx-text-code-size` | `var(--nx-font-size-sm)` | 同左 | 代码 |
| `--nx-text-code-weight` | `var(--nx-font-weight-normal)` | 同左 |  |
| `--nx-text-code-leading` | `1.6` | 同左 |  |
| `--nx-text-code-tracking` | `0em` | 同左 | 字距（奈势本地。Astryx 无此 token） |
| `--nx-text-body-sm-size` | `var(--nx-font-size-sm)` | 同左 | 紧凑正文、表格（奈势本地） |

### layout

| 变量 | 默认或浅色 | 深色 | 用途 |
| --- | --- | --- | --- |
| `--nx-measure` | `36em` | 同左 | 中文段落行宽上限 ≈ 36 字 |
| `--nx-page-max` | `1240px` | 同左 |  |
| `--nx-sidebar` | `176px` | 同左 |  |
| `--nx-sidebar-compact` | `64px` | 同左 |  |

### spacing

| 变量 | 默认或浅色 | 深色 | 用途 |
| --- | --- | --- | --- |
| `--nx-spacing-0` | `0rem` | 同左 |  |
| `--nx-spacing-0-5` | `0.125rem` | 同左 |  |
| `--nx-spacing-1` | `0.25rem` | 同左 |  |
| `--nx-spacing-1-5` | `0.375rem` | 同左 |  |
| `--nx-spacing-2` | `0.5rem` | 同左 |  |
| `--nx-spacing-3` | `0.75rem` | 同左 |  |
| `--nx-spacing-4` | `1rem` | 同左 |  |
| `--nx-spacing-5` | `1.25rem` | 同左 |  |
| `--nx-spacing-6` | `1.5rem` | 同左 |  |
| `--nx-spacing-7` | `1.75rem` | 同左 |  |
| `--nx-spacing-8` | `2rem` | 同左 |  |
| `--nx-spacing-9` | `2.25rem` | 同左 |  |
| `--nx-spacing-10` | `2.5rem` | 同左 |  |
| `--nx-spacing-11` | `2.75rem` | 同左 |  |
| `--nx-spacing-12` | `3rem` | 同左 |  |
| `--nx-spacing-16` | `4rem` | 同左 | 奈势本地 · 区块级大间距 |
| `--nx-spacing-20` | `5rem` | 同左 | 奈势本地 · 区块级大间距 |
| `--nx-spacing-24` | `6rem` | 同左 | 奈势本地 · 区块级大间距 |
| `--nx-space-tight` | `var(--nx-spacing-2)` | 同左 | 8px · 标签与字段、图标与文字 |
| `--nx-space-related` | `var(--nx-spacing-4)` | 同左 | 16px · 同组元素之间 |
| `--nx-space-group` | `var(--nx-spacing-8)` | 同左 | 32px · 组与组之间 |
| `--nx-space-section` | `var(--nx-spacing-24)` | 同左 | 96px · 页面区块之间（移动端 spacing-16 = 64px） |
| `--nx-space-card` | `var(--nx-spacing-8)` | 同左 | 32px · 卡片内边距（紧凑卡片 spacing-6） |
| `--nx-space-control-x` | `var(--nx-spacing-4)` | 同左 | 16px · 按钮/输入框水平内边距 |

### size

| 变量 | 默认或浅色 | 深色 | 用途 |
| --- | --- | --- | --- |
| `--nx-size-element-sm` | `32px` | 同左 | 紧凑控件 |
| `--nx-size-element-md` | `40px` | 同左 | 默认按钮/输入框 |
| `--nx-size-element-lg` | `48px` | 同左 | 营销页大按钮、移动端 |

### border

| 变量 | 默认或浅色 | 深色 | 用途 |
| --- | --- | --- | --- |
| `--nx-border-width` | `1px` | 同左 |  |

### focus

| 变量 | 默认或浅色 | 深色 | 用途 |
| --- | --- | --- | --- |
| `--nx-focus-outline-width` | `2px` | 同左 |  |
| `--nx-focus-outline-style` | `solid` | 同左 |  |
| `--nx-focus-outline-color` | `var(--nx-color-border-accent)` | 同左 | 浅色奈势紫 / 深色薰衣草 |
| `--nx-focus-outline-offset` | `2px` | 同左 |  |

### radius

| 变量 | 默认或浅色 | 深色 | 用途 |
| --- | --- | --- | --- |
| `--nx-radius-none` | `0px` | 同左 |  |
| `--nx-radius-inner` | `0.375rem` | 同左 | 6px · 嵌套在控件/卡片里的元素、代码片段 |
| `--nx-radius-element` | `0.625rem` | 同左 | 10px · 按钮、输入框、下拉、小图 |
| `--nx-radius-container` | `1rem` | 同左 | 16px · 卡片、弹窗、提示条、菜单 |
| `--nx-radius-page` | `1.75rem` | 同左 | 28px · Hero、特性大面板、封面卡 |
| `--nx-radius-chat` | `var(--nx-radius-page)` | 同左 | 对话气泡容器，同 page |
| `--nx-radius-full` | `9999px` | 同左 | 胶囊 · 标签、头像、开关 |

### shadow

| 变量 | 默认或浅色 | 深色 | 用途 |
| --- | --- | --- | --- |
| `--nx-shadow-low` | `0 1px 2px rgba(38, 38, 38, 0.04), 0 2px 8px rgba(44, 27, 69, 0.05)` | `0 1px 2px rgba(0, 0, 0, 0.30), 0 2px 8px rgba(0, 0, 0, 0.30), inset 0 0 0 1px rgba(246, 246, 248, 0.06)` | 悬停抬起的卡片、吸顶栏 |
| `--nx-shadow-med` | `0 2px 4px rgba(38, 38, 38, 0.04), 0 8px 20px rgba(44, 27, 69, 0.07)` | `0 2px 4px rgba(0, 0, 0, 0.35), 0 8px 20px rgba(0, 0, 0, 0.45), inset 0 0 0 1px rgba(246, 246, 248, 0.08)` | 下拉菜单、气泡、浮动工具条 |
| `--nx-shadow-high` | `0 4px 8px rgba(38, 38, 38, 0.05), 0 16px 40px rgba(44, 27, 69, 0.10)` | `0 4px 8px rgba(0, 0, 0, 0.45), 0 16px 40px rgba(0, 0, 0, 0.60), inset 0 0 0 1px rgba(246, 246, 248, 0.10)` | 弹窗、抽屉（最高层） |
| `--nx-shadow-inset-hover` | `inset 0 0 0 2px rgba(38, 38, 38, 0.15)` | `inset 0 0 0 2px rgba(246, 246, 248, 0.20)` | 输入框状态环（不是层级阴影） |
| `--nx-shadow-inset-selected` | `inset 0 0 0 2px rgba(104, 87, 231, 0.50)` | `inset 0 0 0 2px rgba(186, 169, 255, 0.50)` | 输入框状态环（不是层级阴影） |
| `--nx-shadow-inset-success` | `inset 0 0 0 2px rgba(8, 117, 95, 0.30)` | `inset 0 0 0 2px rgba(110, 189, 166, 0.30)` | 输入框状态环（不是层级阴影） |
| `--nx-shadow-inset-warning` | `inset 0 0 0 2px rgba(180, 95, 6, 0.30)` | `inset 0 0 0 2px rgba(244, 164, 104, 0.30)` | 输入框状态环（不是层级阴影） |
| `--nx-shadow-inset-error` | `inset 0 0 0 2px rgba(180, 35, 24, 0.30)` | `inset 0 0 0 2px rgba(247, 134, 118, 0.30)` | 输入框状态环（不是层级阴影） |

### duration

| 变量 | 默认或浅色 | 深色 | 用途 |
| --- | --- | --- | --- |
| `--nx-duration-fast-min` | `95ms` | 同左 |  |
| `--nx-duration-fast` | `125ms` | 同左 | 悬停、按下、开关、颜色变化 |
| `--nx-duration-fast-max` | `165ms` | 同左 |  |
| `--nx-duration-medium-min` | `225ms` | 同左 |  |
| `--nx-duration-medium` | `300ms` | 同左 | 浮层进出、展开收起 |
| `--nx-duration-medium-max` | `400ms` | 同左 |  |
| `--nx-duration-slow-min` | `525ms` | 同左 |  |
| `--nx-duration-slow` | `700ms` | 同左 | 大面积转场、首屏入场（每页至多一处） |
| `--nx-duration-slow-max` | `935ms` | 同左 |  |
| `--nx-duration-exit` | `var(--nx-duration-fast)` | 同左 | 退出比进入快 |

### ease

| 变量 | 默认或浅色 | 深色 | 用途 |
| --- | --- | --- | --- |
| `--nx-ease-standard` | `cubic-bezier(0.24, 1, 0.4, 1)` | 同左 | 默认减速 · 到达与状态变化 |
| `--nx-ease-entrance` | `cubic-bezier(0.24, 1, 0.4, 1)` | 同左 | 入场（不回弹） |
| `--nx-ease-move` | `cubic-bezier(0.24, 1, 0.4, 1)` | 同左 | 位移、尺寸变化 |
| `--nx-ease-exit` | `cubic-bezier(0.3, 0, 0.6, 0.6)` | 同左 | 离场 · 从静止加速离开 |

## 兼容别名

| 变量 | 转向或原值 |
| --- | --- |
| `--nx-line` | `var(--nx-color-border)` |
| `--nx-line-strong` | `rgba(0, 0, 0, .14)` |
| `--nx-focus` | `rgba(104, 87, 231, .3)` |
| `--nx-coral-tint` | `rgba(255, 96, 74, .12)` |
| `--nx-purple-hover` | `var(--nx-purple-deep)` |
| `--nx-purple-soft` | `var(--nx-mist)` |
| `--nx-purple-tint` | `var(--nx-mist)` |
| `--nx-purple-on-dark` | `var(--nx-lavender)` |
| `--nx-surface-violet` | `var(--nx-mist)` |
| `--nx-orange` | `var(--nx-coral)` |
| `--nx-logo-charcoal` | `var(--nx-ink)` |
| `--nx-muted` | `var(--nx-gray)` |
| `--nx-subtle` | `var(--nx-gray)` |
| `--nx-surface-2` | `var(--nx-surface)` |
| `--nx-parchment` | `var(--nx-surface)` |
| `--nx-canvas` | `var(--nx-white)` |
| `--nx-dark` | `var(--nx-ink)` |
| `--nx-dark-navy` | `var(--nx-ink)` |
| `--nx-dark-panel` | `var(--nx-ink)` |
| `--nx-dark-neutral` | `var(--nx-ink)` |
| `--nx-ext-deep-violet` | `var(--nx-purple-deep)` |
| `--nx-ext-lavender` | `var(--nx-lavender)` |
| `--nx-ext-mist` | `var(--nx-mist)` |
| `--nx-font` | `var(--nx-font-family-body)` |
| `--nx-font-text` | `var(--nx-font-family-body)` |
| `--nx-font-display` | `var(--nx-font-family-heading)` |
| `--nx-font-brand` | `var(--nx-font-family-body)` |
| `--nx-font-mono` | `var(--nx-font-family-code)` |
| `--nx-weight-regular` | `var(--nx-font-weight-normal)` |
| `--nx-weight-medium` | `var(--nx-font-weight-medium)` |
| `--nx-weight-semibold` | `var(--nx-font-weight-semibold)` |
| `--nx-weight-bold` | `var(--nx-font-weight-bold)` |
| `--nx-radius-xs` | `5px` |
| `--nx-radius-sm` | `8px` |
| `--nx-radius-control` | `10px` |
| `--nx-radius-control-lg` | `12px` |
| `--nx-radius-card` | `16px` |
| `--nx-radius-card-lg` | `18px` |
| `--nx-radius-panel` | `20px` |
| `--nx-radius-hero` | `22px` |
| `--nx-radius-feature` | `24px` |
| `--nx-radius-pill` | `999px` |
| `--nx-shadow-floating` | `0 14px 40px rgba(38, 38, 38, .13)` |
| `--nx-space-1` | `4px` |
| `--nx-space-2` | `6px` |
| `--nx-space-3` | `8px` |
| `--nx-space-4` | `10px` |
| `--nx-space-5` | `12px` |
| `--nx-space-6` | `14px` |
| `--nx-space-7` | `16px` |
| `--nx-space-8` | `18px` |
| `--nx-space-9` | `20px` |
| `--nx-space-10` | `22px` |
| `--nx-space-11` | `24px` |
| `--nx-space-12` | `28px` |
| `--nx-space-13` | `30px` |
| `--nx-space-14` | `34px` |
| `--nx-space-15` | `40px` |
| `--nx-space-16` | `44px` |
| `--nx-space-17` | `56px` |
| `--nx-space-18` | `68px` |

## 验证与迁移

浅深各检查 66 组，浅色 8 组、深色 2 组需要限制用途，未处理失败为 0。结果只覆盖所列前景与背景组合。请结合实际字体、半透明叠层与交互状态验收。

- 保留现有主按钮、破坏性按钮和产品功能色。原始色与组件状态分别维护。
- 新紫阶的色板锚点为 5、20、45、80、95。35 与 40 额外锁定原有按钮状态。中性阶 80 对齐银灰。
- 选中标签的正文使用深紫，灰色标签的浅色模式正文使用中性灰 40 档。
- 保留界面、印刷、社媒、视频等各自的使用限制。不得改变小奈卫衣、左袖十二格标和犄角来匹配背景。
