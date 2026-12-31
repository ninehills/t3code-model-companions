# T3 Code 四模型夜景插画主题

## 角色来源与三档预览

每格链接指向对应的原始素材或作者原帖。矩阵图使用同一套主题配置在 Chromium 中渲染。

| 模型家族 | Low · 低 | Medium · 中 | High · 高 |
| --- | --- | --- | --- |
| Gemini | [ApprenTice](https://github.com/Apprentice-Geo/AI-Fanworks/blob/ee1f5176710f3bcfd60ee5cb0af00f77ed96748e/ApprenTice/AI-Girls-and-Chibis/Gemini-Chibi.png) | [OrangeOrcaDraws · Helium](https://github.com/OrangeOrcaDraws/gemini-chan-theme/blob/2562cf97288747505868e1bbd8f9275ed8e73e0b/assets/home-helium.webp) | [ApprenTice](https://github.com/Apprentice-Geo/AI-Fanworks/blob/ee1f5176710f3bcfd60ee5cb0af00f77ed96748e/ApprenTice/AI-Girls-and-Chibis/Gemini-Girl.png) |
| Claude | [OrangeOrcaDraws · 站姿](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet/blob/611002de167280cae9e54e66ae85d873e7fad49b/assets/characters/claude/states/idle_01.png) | [Claude 大小姐的日记本 · 阅读](https://github.com/opsCar/claude-daxiaojie-assets/blob/a7e01f61af5e7963c1616cca8bd4101ec5d959d1/full-body/pose_read_book.png) | [ApprenTice](https://github.com/Apprentice-Geo/AI-Fanworks/blob/ee1f5176710f3bcfd60ee5cb0af00f77ed96748e/ApprenTice/AI-Girls-and-Chibis/Claude-Girl.png) |
| GPT | [Isk 真白 · 流口水](https://x.com/iskunzhenbai/status/2131801701833437679) | [WPH666-py · 白龙娘](https://github.com/WPH666-py/AI-Family-Skin-Suit3/blob/aae8e994d34bb77455d105fc5174e9acd58a47cd/assets/01-dragon.jpg) | [ApprenTice](https://github.com/Apprentice-Geo/AI-Fanworks/blob/ee1f5176710f3bcfd60ee5cb0af00f77ed96748e/ApprenTice/AI-Girls-and-Chibis/ChatGPT-Girl.png) |
| DeepSeek | [ApprenTice](https://github.com/Apprentice-Geo/AI-Fanworks/blob/ee1f5176710f3bcfd60ee5cb0af00f77ed96748e/ApprenTice/AI-Girls-and-Chibis/DeepSeek-Chibi.png) | [AnimaVN · 捧碗](https://github.com/JayziLi/AnimaVN/blob/cfff9e8f43d4747e9f8ceb7cef91336efad1c434/AnimaBackend/app/seed_data/deepseek-chan/sprites/09.webp) | [ApprenTice](https://github.com/Apprentice-Geo/AI-Fanworks/blob/ee1f5176710f3bcfd60ee5cb0af00f77ed96748e/ApprenTice/AI-Girls-and-Chibis/DeepSeek-Girl.png) |

**各项素材沿用原始许可。** 角色原型、设定图、配色参考和改编说明见[署名与许可](#署名与许可)。[初版四角色来源与预览](CLASSIC.md)

[![四行依次是 Gemini、Claude、GPT 和 DeepSeek，每行从左至右为 Low、Medium、High](matrix.jpg)](matrix.jpg)

## 安装

1. [下载 ZIP](https://github.com/ninehills/t3code-model-companions/archive/refs/heads/main.zip) 并解压。
2. 将 [model-nocturne.json](model-nocturne.json) 和 [model-nocturne.webp](model-nocturne.webp) 一起复制到 T3 Code 主题目录。macOS 默认目录为 `~/.t3/userdata/themes/`。更新时同时替换两个文件。
3. 打开 T3 Code 设置中的「主题」，选择「四模型 · 夜景插画」和深色模式。若列表未刷新，重新打开 T3 Code。

## 切换规则

模型家族决定配色和角色。思考等级决定立绘、大小和背景光效。Gemini 各型号共用同一套三档规则。右侧会话详情展开时，角色移到卡片下方。

| 档位 | 思考等级 |
| --- | --- |
| Low | None、Off、Minimal、Low |
| Medium | Medium，或界面未显示等级 |
| High | High、Extra High、XHigh、Max、Ultra 等 |

主题通过 CSS 读取模型选择按钮的 `aria-label` 和等级图标 `data-composer-effort-glyph`。文字优先，图标按亮起的格数映射。具体档位由模型提供方决定。未知家族隐藏立绘。12 张透明立绘共用一张约 926 KiB 的静态 WebP。

## 运行状态流光

会话运行期间，主题通过纯 CSS `@property` 与 `conic-gradient` 镂空边框渲染旋转流光，颜色随当前模型配色自动切换：

- **侧边栏进行中会话**：匹配 `data-sidebar-section="working"` 或包含运行/等待状态图标（`svg.lucide-circle-dashed`、`svg.lucide-circle-dot-dashed`）的 `[data-thread-item]`，在 `[data-sidebar-row]` 边缘渲染流光边框并保持文字全亮，状态图标轻缓旋转；当线程分组或项目文件夹收起（`aria-expanded="false"`）且右侧汇总状态为运行中或等待中时，流光自动切换至该分组头部。
- **当前进行中对话**：匹配停止生成按钮、`[data-streaming]`、`[data-timeline-row-kind="working" / "work-live"]`、后台任务等待/运行条（`[data-thread-now-line="true"]` 内的 `svg.lucide-terminal` / `svg.lucide-circle-dashed`）或侧边栏当前激活且处于运行/等待态的会话，在 `[data-slot="composer-host"]` 边缘渲染流光边框，背景星环同步呼吸。
- **减弱动态效果**：系统开启 `prefers-reduced-motion: reduce` 时停止旋转动画，保留静态高亮边框。

## 侧边栏分组暗色马卡龙配色

深色模式下，主题在 `.group/thread-group`（分组头部）与 `[data-thread-item]::before`（组内成员背景层）局部覆写全套 18 种 Tailwind `--color-<color>-400` 变量为等明度、低饱和的暗色马卡龙色：

- **作用域隔离**：组内成员仅在 `::before` 伪元素上覆写色板变量，不继承给行内 PR、Issue 与状态图标。
- **视觉层次**：分组头部背景混色比例提升至 `14%`，组内成员保持 `10%`，并为分组 Lucide 图标添加柔和微光。

## 署名与许可

- **ApprenTice** 的六张插画由 [AI Girls Atlas](https://github.com/HABAI182/ai-girls-atlas/blob/18b5a94e38b193fa44873486394e6b50659ee67f/THIRD_PARTY_NOTICES.md) 收录，参考 [ZipZipPipe（胖次狐）](https://space.bilibili.com/4168597) 的角色设计。DeepSeek 原型为[上善无形](https://www.pixiv.net/users/62155430)的「溟月」。[原作者授权说明](https://github.com/Apprentice-Geo/AI-Fanworks/blob/ee1f5176710f3bcfd60ee5cb0af00f77ed96748e/ApprenTice/AI-Girls-and-Chibis/README.md)
- **OrangeOrcaDraws** 创作了 Gemini 壁纸与 Claude 站姿。夜景配色参考 [Carbon](https://github.com/OrangeOrcaDraws/gemini-chan-theme/blob/2562cf97288747505868e1bbd8f9275ed8e73e0b/themes/gemini-carbon.json)、[Neon](https://github.com/OrangeOrcaDraws/gemini-chan-theme/blob/2562cf97288747505868e1bbd8f9275ed8e73e0b/themes/gemini-neon.json) 和 [Helium](https://github.com/OrangeOrcaDraws/gemini-chan-theme/blob/2562cf97288747505868e1bbd8f9275ed8e73e0b/themes/gemini-helium.json)。[壁纸授权说明](https://github.com/OrangeOrcaDraws/gemini-chan-theme/blob/2562cf97288747505868e1bbd8f9275ed8e73e0b/README.md#license--credits) · [配置许可](licenses/gemini-chan-theme.LICENSE) · [桌宠素材条款](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet#license)
- **Claude 中档**　素材：Claude大小姐的日记本（[opsCar/claude-daxiaojie-assets](https://github.com/opsCar/claude-daxiaojie-assets)）· 角色设定：ZipZipPipe（胖次狐）· 设定图：[lmy414/ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets) · CC BY-NC-SA 4.0。
- **GPT** 低档取自 [Isk 真白原帖](https://x.com/iskunzhenbai/status/2131801701833437679) 的角色区域，未查到单独的再分发声明。中档来自 [WPH666-py](https://github.com/WPH666-py/AI-Family-Skin-Suit3)，附[上游项目许可](licenses/AI-Family-Skin-Suit3.LICENSE)。
- **DeepSeek 中档**　原型为上善无形的「溟月」，女仆造型由 [ZipZipPipe](https://www.pixiv.net/artworks/148186519) 设计，AnimaVN 绘制表情差分。[原始署名与授权](https://github.com/JayziLi/AnimaVN/blob/cfff9e8f43d4747e9f8ceb7cef91336efad1c434/AnimaBackend/app/seed_data/deepseek-chan/CREDITS.txt)

本主题对部分素材裁切、分离背景，并将立绘缩放、排列为静态图集。采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 的素材及相应改编沿用该许可，分享时须署名、注明改动、限非商业用途并以相同方式共享。其他素材按各自作者的条款使用。
