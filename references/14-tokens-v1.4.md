# 14 奈势AI 品牌规范 v3.0 · 设计 Token v1.4.0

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

## 常用语义色

| 语义变量 | 浅色 | 深色 | 说明 |
| --- | --- | --- | --- |
| `--nx-color-background-body` | #F6F6F8 | #262626 | 页面底（最底层） |
| `--nx-color-background-card` | #FFFFFF | #313030 | 卡片、列表容器（比页面高一层） |
| `--nx-color-background-error-inverted` | #B42318 | #B42318 | 反相面上的错误填充（错误 Toast 底）。浅/深都用 #B42318，配 #F6F6F8 字 |
| `--nx-color-background-brand` | #EDE9FF | #2C1B45 | 品牌浅底面板。深色模式为深紫。 |
| `--nx-color-text-primary` | #262626 | #F6F6F8 | 标题、正文 |
| `--nx-color-text-secondary` | #6E6E73 | #BABABE | 说明与元信息。雾紫表面请选 on-accent-muted。 |
| `--nx-color-text-accent` | #6857E7 | #BAA9FF | 链接与品牌文字。浅色模式下用在白色和浅灰底，雾紫底正文请选 on-accent-muted。 |
| `--nx-color-border-accent` | #6857E7 | #BAA9FF | 选中描边。深色下的纯图形选中态 |
| `--nx-color-accent` | #6857E7 | #6857E7 | 主按钮、选中、开关。每个操作组只有一个 |
| `--nx-color-on-accent` | #FFFFFF | #FFFFFF | 主行动 |
| `--nx-color-accent-muted` | #EDE9FF | #2C1B45 | 选中底、品牌标签底 |
| `--nx-color-on-accent-muted` | #2C1B45 | #BAA9FF | 选中底上的文字 |
| `--nx-color-accent-hover` | #5F4AD4 | #5F4AD4 | 主行动悬停（Astryx 用 overlay 叠加实现，见映射表） |
| `--nx-color-accent-pressed` | #5743B7 | #5743B7 | 主行动按下 |
| `--nx-color-accent-muted-hover` | #DCD5FF | #392766 | 浅底悬停 |
| `--nx-color-button-danger` | #FF604A | #FF604A | 破坏性/强调按钮填充 · 奈势标准珊瑚橙 #FF604A。白字仅 2.98:1，必须配墨黑字（5.06:1）。不改全局 --color-error，以免影响 Toast 与状态色。浅色与深色相同。 |
| `--nx-color-on-button-danger` | #262626 | #262626 | 危险按钮上的文字与图标 · 品牌墨黑 #262626。浅色与深色均 5.06:1。 |
| `--nx-color-button-danger-hover` | #FA5B46 | #FA5B46 | 破坏性按钮悬停色 #FA5B46，与墨黑字对比度 4.79:1。 |
| `--nx-color-button-danger-pressed` | #F75742 | #F75742 | 危险按钮按下 · 沿珊瑚色阶 60→55 再深到 #F75742，配墨黑 4.60:1。浅色与深色相同。 |
| `--nx-color-text-error` | #B42318 | #F78676 | 页面/卡片上的状态文字 |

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

## 验证与迁移

浅深各检查 66 组，浅色 8 组、深色 2 组需要限制用途，未处理失败为 0。结果只覆盖所列前景与背景组合。请结合实际字体、半透明叠层与交互状态验收。

- 保留现有主按钮、破坏性按钮和产品功能色。原始色与组件状态分别维护。
- 新紫阶的色板锚点为 5、20、45、80、95。35 与 40 额外锁定原有按钮状态。中性阶 80 对齐银灰。
- 选中标签的正文使用深紫，灰色标签的浅色模式正文使用中性灰 40 档。
- 保留界面、印刷、社媒、视频等各自的使用限制。不得改变小奈卫衣、左袖十二格标和犄角来匹配背景。

完整清单见 [Token 规范](spec-v1.4.md)。
