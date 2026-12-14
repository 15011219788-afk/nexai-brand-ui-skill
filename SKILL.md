---
name: naishi-brand
description: 奈势AI（NexAI）品牌规范执行包。凡是为奈势AI / NexAI 做任何设计、文案或制作——网站、App、小程序、社交媒体与自媒体（X、小红书、公众号、视频号、抖音、B站、LinkedIn）、PPT、名片海报画册等对外物料、活动物料（背景板、易拉宝、展台、胸牌、礼品）、办公环境标识——在动手前使用本 Skill，并在交付前按清单自检。
---

# 奈势AI 品牌规范（naishi-brand · v3.0 / 小奈 IP v2.9）

以 2026-12-14 的 `奈势AI-logo.svg` 为当前品牌色与横标来源。使用 [品牌站](https://brand.nexai.link/) 和本仓库的官方文件。产品语义令牌版本为 1.4.0。小奈 IP 2.9 沿用已定稿造型。所有场景优先展示 3D 小奈，平面版保留为备选。

## 0. 固定信息（原文照用，不改写）

| 项目 | 内容 |
|---|---|
| 中文品牌名 | **奈势AI**（无空格，AI 大写） |
| 英文品牌名 | **NexAI**（不写 Nex AI / NEXAI / Nexai） |
| 使命 | **成就每一位AI创造者**（英文 Empower Every AI Builder） |
| 愿景 | **全球领先的下一代AI共创平台** |
| 口号 | **一起热爱，一起成长！**（全角逗号与感叹号） |
| 官网 | **nexai.link**；需可点击链接时 **https://nexai.link**（全小写、无 www、无结尾斜杠） |
| 品牌规范站 | **https://brand.nexai.link**（组件库 https://brand.nexai.link/components.html；下载 https://brand.nexai.link/downloads.html） |
| 品牌个性 | **Open 开放 · Partner 伙伴 · Create 创造**（v1.2 起品牌个性与核心价值合并为这一组） |
| 吉祥物 | 小奈；产品内 AI 伙伴称"小奈同学" |

愿景与口号暂无官方英文，不要自行翻译；需要时向用户/品牌组确认。

## 1. 先选触点和模板

1. 明确受众、交付渠道、尺寸、核心信息和主行动。优先读取下面对应的规范，再选文件。
2. 取官方 Logo 与小奈。使用 `assets/color/nexai-swatches.json` 中标记为 `in_palette` 的 12 色。不要重画、镜像、改色、拉伸或自行拼写字标。
3. 用 MiSans 分出标题、说明和动作。检查角色、文字与标志的净空，按真实尺寸预览。外发前检查事实、数值、来源、授权、链接与导出结果。
4. [品牌手册](https://brand.nexai.link/downloads/nexai-guidelines-v3.pdf) 和 [下载中心](https://brand.nexai.link/downloads.html) 提供完整版本。只收到本文件时从 `https://raw.githubusercontent.com/15011219788-afk/nexai-brand-ui-skill/main/` 加下方路径读取。

| 要做什么 | 先读 | 取用 |
|---|---|---|
| 品牌介绍、标志 | [01](references/01-foundation.md) / [02](references/02-logo.md) | `assets/logo/svg/` 原件，`assets/logo/png/` 位图 |
| 色彩、字体、摄影 | [03](references/03-color.md) / [04](references/04-typography.md) / [05](references/05-graphics.md) | `assets/color/` 色板；品牌图库的历史物料仅供版式参考 |
| 小奈动作、头像及周边 | [06](references/06-mascot.md) | `assets/mascot/` 的 00–08、头像与静态表情，以及 [24 款循环动图](https://brand.nexai.link/downloads/xiaonai-motion-v3.zip) |
| 网页、App、小程序 | [07](references/07-digital-product.md) / [14](references/14-tokens-v1.4.md) / [产品细则](references/spec-v1.4.md) | [可交互示例](https://brand.nexai.link/assets/brand-v3/product/index.html) 与 `assets/tokens/tokens.css` |
| 社媒与视频 | [08](references/08-social-media.md) | `assets/social/` 的 HTML 模板和 [改字工具](https://brand.nexai.link/assets/brand-v3/studio/index.html) |
| PPT 与数据图表 | [09](references/09-ppt.md) | `assets/office/nexai-presentation.potx`，2 套母版，11 种版式 |
| 海报、名片、纸品 | [10](references/10-collateral.md) | `assets/layouts/catalog.json` 列出 26 款，按 id 读取 `https://brand.nexai.link/assets/brand-v3/studio/svg/{id}.svg` |
| 活动、导视、展位、周边 | [11](references/11-events.md) / [12](references/12-workplace.md) | [活动主屏](https://brand.nexai.link/assets/brand-v3/studio/index.html#stage) 和 [立牌](https://brand.nexai.link/assets/brand-v3/studio/index.html#rollup) |
| 日常办公、签名、邮件、台账 | [15](references/15-office.md) / [13](references/13-governance.md) | `assets/office/`、[发布清单](https://brand.nexai.link/applications.html#touchpoints) |

## 2. 各场景共用规则

- 组合优先横版，安全空间为图形标高度的一半。横版最小高度 24 px，印刷宽度至少 25 mm。彩色标配白底或浅底，渐变图形配白字用于夜紫或样稿深底 `#150226`；奈势紫和深紫上用全白标。标志渐变仅限图形，20% 为 `#7417FF`，100% 为 `#FE6702`。
- 紫色系为雾紫 #EDE9FF、薰衣草紫 #BAA9FF、深紫 #2C1B45、夜紫 #15072C。中性色为浅灰 #F6F6F8、银灰 #C8C8CC、中灰 #6E6E73、墨黑 #262626。奈势紫 #6857E7 负责主行动，珊瑚橙 #FF604A、天蓝 #4DBFFF、鲜绿 #4DFF73 可作点缀。白色单列。不要把蓝和绿直接当作界面状态色。
- 海报参照 2026-12-14 12:30 更新的[四幅源稿](https://brand.nexai.link/applications.html#signature)。夜紫和雾紫两种纯底，竖版的标志靠右上，横版的标志靠左上，均用横向 Logo。左对齐轻字标题，网址用 NexAI.Link 转曲原件。3D 小奈近景置于下方或右侧，按源稿自然出画。除海报取景以外，角色原件仍须完整等比使用。
- 产品只引用 `--nx-color-*`，浅色和深色分别检查。主按钮奈势紫白字，悬停 #5F4AD4、按下 #5743B7。破坏性按钮用珊瑚橙配墨黑；警告与错误沿用独立语义。雾紫底正文用深紫或墨黑。正文至少 4.5∶1，大字、图标和控件至少 3∶1。阅读 [对比报告](references/contrast-report.md) 中的 10 组限用组合。
- 中英文和数字统一用 MiSans，网页标题 600。印刷先打样，供外部阅读的文稿与演示导出 PDF 后逐页核对。
### 小奈 IP v2.9

- 选用动作、头像、表情、海报、社媒、演示、印刷和产品示例时，均先展示 3D 版。需要平面风格或矢量工艺时，改用同编号的平面原件。并排比较时，3D 在左或在上。
- 开始前阅读 [小奈使用规范](references/06-mascot.md)。线上入口 https://brand.nexai.link/mascot.html 。图库共 141 项，历史作品仅供参考。
- 3D 主造型是眨眼比耶、怀抱银色平板的小奈。保留三阶珊瑚橙角、白色圆鬃、上翘短尾、紫色卫衣、仅左袖淡紫 12 方块标和完整单蹄。不得镜像、拉伸、重画、换色、裁角、加耳机或悬浮四角星。
- 3D 与平面动作同号。00 主造型、01 编程、02 灵感、03 白板、04 分享、05 侧耳倾听、06 抱心鼓励、07 预审、08 庆祝。3D 用 `poses/` 的官方 PNG。3D 头像用 `avatar/`。
- 平面版使用 `assets/mascot/flat-svg/xiaonai-v2.9-*.svg` 或 `flat-poses-png/` 下同名 4096 像素透明 PNG。等比完整放置。保留角色原有标识，不镜像、不另贴标。三视图和表情沿用 v2.6 的造型，表情配字和头像背景按品牌规范 3.0 更新。
- 24 款循环表情包含 12 款 3D 和 12 款平面表情。默认展示 3D 版。GIF 带字版 320 × 375、无字版 320 × 320。透明动画 WebP 带字版 512 × 600、无字版 512 × 512。保留静态 PNG 和平面 SVG 原件。[预览动态表情](https://brand.nexai.link/mascot.html#stickers) · [下载动图包](https://brand.nexai.link/downloads/xiaonai-motion-v3.zip)
- 头像统一用 00 号主造型，轻歪头、眨眼比耶、左臂抱平板。平面头像、助教徽章和两款单色标请取 `assets/mascot/flat-svg/avatars/` 对应 SVG，或 `assets/mascot/flat-avatars-png/` 的 400、1024、4096 像素 PNG。使用专用文件，不从全身图自行裁切，不再用正面双手插袋版。
- 文字、小奈和 Logo 各自留出空间。与文字间距至少一个图形标高，与 Logo 间距至少 2X，小奈高度至少为 Logo 的 3 倍。通常在饱和色上用浅色承托。海报可按主视觉原稿采用纯底半身特写。
- 产品内称「小奈同学」。用平实的伙伴语气给出下一步，关键操作先确认。不得暗示认证或收益担保。严肃场景不用表情包。

### 文案与可信边界
- 禁止：空泛口号（重塑未来/颠覆）、保证就业或薪资、"国际标准认证"、学位等价、把 AI 预审写成认证、把链接写成原创证明、假数据与假合作方。
- 中英文之间加半角空格（品牌名与使命/愿景原文除外）；产品栏目沿用"我的 AI 护照 / AI护照、项目、社区、机会"。

## 3. 交付核对

确认文件能打开、图文无重叠、图形不变形、没有未替换的示例数字或联系方式。网页在 320、390、平板、桌面检查键盘焦点、文字放大和深浅模式。对外承诺、未经授权的联名、缺少素材和关键业务事实时，标明待确认项。交付时区分来源文件、应用建议和实际完成的检查，不声称已经获得审批。
