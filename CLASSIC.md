# T3 Code 四模型静态角色主题

## 角色与素材来源

| 角色 | 来源项目 | 原始素材 | 主题色 |
| --- | --- | --- | --- |
| Gemini 娘 | [OrangeOrcaDraws/gemini-chan-antigravity-pet](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet) | [idle_01.png](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet/blob/611002de167280cae9e54e66ae85d873e7fad49b/assets/states/idle_01.png) | 蓝紫 |
| GPT 白龙娘 | [OrangeOrcaDraws/gpt-chan-codex-pet](https://github.com/OrangeOrcaDraws/gpt-chan-codex-pet) | [idle.webp](https://github.com/OrangeOrcaDraws/gpt-chan-codex-pet/blob/6d2effb73025b4b8f68bef6a52dd988cd2458f6c/docs/images/idle.webp) | 银紫 |
| Claude 大小姐 | [OrangeOrcaDraws/gemini-chan-antigravity-pet](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet) | [idle_01.png](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet/blob/611002de167280cae9e54e66ae85d873e7fad49b/assets/characters/claude/states/idle_01.png) | 暖橙 |
| DeepSeek 大肥鱼 | [1190fasheqi/dafeiyu-pet](https://github.com/1190fasheqi/dafeiyu-pet) | [正面.png](https://github.com/1190fasheqi/dafeiyu-pet/blob/5b0e01856116bd2bae82df1f43c32faa5f056196/sprites/%E6%AD%A3%E9%9D%A2.png) | 深海蓝 |

> **原始许可**　各项素材沿用来源项目的原始许可。Gemini 和 Claude 美术由 [@OrangeOrcaDraws](https://github.com/OrangeOrcaDraws) 创作，非商业使用和分享须署名，商业使用需取得作者许可。详见[上游说明](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet#license)。
>
> 许可原文　[Gemini 与 Claude](licenses/gemini-chan-antigravity-pet.LICENSE) · [GPT](licenses/gpt-chan-codex-pet.LICENSE) · [DeepSeek](licenses/dafeiyu-pet.LICENSE)

![从左到右依次为 Gemini、GPT、Claude、DeepSeek 的静态角色与背景效果](preview.jpg)

T3 Code 切换模型时，右侧角色、聊天背景、侧栏和输入框同步换色。四个角色共用一张约 178 KiB 的静态 WebP。GPT 取自待机动画首帧。主题不运行脚本、不轮询模型，也不播放动画。

## 安装

1. [下载仓库 ZIP](https://github.com/ninehills/t3code-model-companions/archive/refs/heads/main.zip) 并解压。
2. 将 [model-companions.json](model-companions.json) 和 [model-companions.webp](model-companions.webp) 一起复制到 T3 Code 的主题目录。本机 macOS 默认目录为 `~/.t3/userdata/themes/`。保留两个文件的同名部分。
3. 打开 T3 Code 的「设置 → 主题」，选择「四种模型 · 静态角色」和深色模式。若列表未刷新，重新打开 T3 Code。

## 匹配规则

主题通过 CSS 匹配模型选择按钮的 `aria-label`，忽略英文大小写。匹配范围仅限模型选择按钮，聊天正文不参与匹配。

| 模型 | 匹配关键词 |
| --- | --- |
| Gemini | Gemini、双子座 |
| GPT | GPT、Codex、OpenAI、o3-mini、o4-mini |
| Claude | Claude、Sonnet、Opus、Haiku、Anthropic、克劳德 |
| DeepSeek | DeepSeek、Deep-Seek、Deep Seek、Deep_Seek、深度求索、大肥鱼 |

未匹配时隐藏角色，保留深蓝色背景。同一窗口若同时匹配多个系列，按 DeepSeek、Claude、Gemini、GPT 的顺序优先显示。右侧会话详情卡片展开时，角色自动移到卡片下方。

主题依赖 T3 Code 的界面属性。若升级后角色消失，请检查模型选择按钮是否仍提供 `data-chat-provider-model-picker` 和包含模型名称的 `aria-label`。
