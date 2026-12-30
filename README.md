# 对白线 · Dialogue Line

**SillyTavern 独立扩展 · 多角色中文配音 · v1.24.4**

一张卡里有多人说话？给每个人选好音色，点聊天原文中带虚线的台词，就能听到对应角色的声音。想接着听，打开自动模式；想按自己的速度看，拖动阅读线。

**[在线使用手册 ↗](https://wudong555.github.io/SillyTavern-Dialogue-Track/)** · [安装](#install) · [缓存规则](https://wudong555.github.io/SillyTavern-Dialogue-Track/#cache) · [常见问题](#faq) · [更新日志](CHANGELOG.md) · [下载独立版](https://github.com/WUDONG555/SillyTavern-Dialogue-Track/releases/latest) · [旧版教程](GUIDE.md)（已停止更新）

![对白记录示例，逐句核对角色、语气，播放或收藏台词](records.png)

<a id="install"></a>

## 安装与更新

**「对白声轨」从 v1.24.3 起更名为「对白线」。** 仓库地址和安装目录不变。已安装的用户直接更新即可，无需卸载或重新配置。

无需酒馆助手、Extras 或额外的服务器插件。若用过脚本版，请先停用助手里的旧脚本，避免重复调用。

1. 打开 SillyTavern 的 **扩展 → 安装扩展**，粘贴下方地址并安装。
2. 刷新酒馆，打开一个角色聊天，在 **扩展 → 对白线 → 打开设置** 进入面板。也可以点波形悬浮球。
3. 后续在扩展管理里检查更新。手机访问同一台酒馆时，刷新页面即可加载扩展，浏览器本地设置需要另行配置。

```text
https://github.com/WUDONG555/SillyTavern-Dialogue-Track
```

<details>
<summary>手动安装、覆盖升级或卸载</summary>

从 [Releases](https://github.com/WUDONG555/SillyTavern-Dialogue-Track/releases) 下载附件 `dialogue-track-1.24.4.zip`。把解压后的 `dialogue-track` 整个文件夹放入酒馆的 `data/default-user/extensions/`。多用户环境请将 `default-user` 换成自己的用户目录。全用户安装可改用 `public/scripts/extensions/third-party/`。只选一个位置。

检查 `dialogue-track/manifest.json` 和 `dialogue-track/index.js` 是否同级，刷新酒馆。手动升级时覆盖原目录，不要同时安装仓库版和手动版。卸载时移除扩展并刷新。浏览器数据会保留，如需清除请先在面板中清理缓存、收藏、连接密钥和 Fish 登录。

</details>

## 第一次配音

> [!IMPORTANT]
> 新卡默认自动分析并预合成。分析和合成可能分别计费。想控制第一次测试的用量，先在「播放设置」关闭自动分析并保存，再点「对白记录 → 只分析」，核对台词后点一句试听。

| 步骤 | 在哪里操作 | 怎么确认 |
| --- | --- | --- |
| 1 · 连接分析模型 | 「连接设置」选酒馆主 AI（聊天补全）或独立 AI | 只想检查发送内容，可用「提示词 → 空发预览」，不会调用模型 |
| 2 · 分配声音 | 选语音服务，在「角色配音」填写实际人物名、别名和音色，保存设置 | 例如人物名填「林夏」，别名填「小夏」。多人分别添加 |
| 3 · 检查对白 | 「对白记录」留空楼层，点「只分析」 | 核对说话者和原句。认错人时直接改下拉框 |
| 4 · 听一句 | 点聊天中带虚线的台词。要给整楼配音可点「处理回复」 | 未开连播时，再点同一句即可停止 |

**Drama 3 升级提示**　内置中文预设默认附带八段对白示例，原内置英文预设已移除。若改过中文预设，先复制留底，再点「恢复默认」并保存。详见[提示词与升级说明](https://wudong555.github.io/SillyTavern-Dialogue-Track/#drama)。

## 你想怎么听？

| 目标 | 操作 |
| --- | --- |
| 边看边听 | 在悬浮菜单开启蓝色「阅读线」，拖到正在看的位置。[播放控制](https://wudong555.github.io/SillyTavern-Dialogue-Track/#play) |
| 逐句连播 | 开启黄色「自动模式」接着听当前点播。取消「只读最新一条 AI 回复」后，也能从画面内第一句开始。要减少自动请求，先了解[合成时机](https://wudong555.github.io/SillyTavern-Dialogue-Track/#modes) |
| 试试同一句的不同读法 | 在实验台比较原声和语气标签，或给不同角色设置独立音效。[试听](https://wudong555.github.io/SillyTavern-Dialogue-Track/#lab) · [音效](https://wudong555.github.io/SillyTavern-Dialogue-Track/#effects) |
| 保存喜欢的片段 | 「缓存与收藏」可检索、回放、下载。收藏独立于普通缓存。[保留范围](https://wudong555.github.io/SillyTavern-Dialogue-Track/#cache) |

<details>
<summary>查看角色配音、手机实验台和音效面板</summary>

![角色配音示例，设置人物名称、别名、音色和音量](roles.png)

<img src="mobile-lab.png" alt="手机实验台，试读文本或分析对白" width="310"> <img src="mobile-effects.png" alt="手机音效页，调节预设强度和人声优化" width="310">

</details>

## 语音服务

| 连接方式 | 选用提示 |
| --- | --- |
| [Fish Audio 网页订阅](https://wudong555.github.io/SillyTavern-Dialogue-Track/#fish) / Fish Audio API | 分别使用账号授权或开发者密钥。使用前确认团队、席位和报价 |
| Latent Audio / [OpenRouter](https://wudong555.github.io/SillyTavern-Dialogue-Track/#router) | 根据服务填写音色短名或 ID。Drama 3 的语气发送方式取决于连接渠道 |
| MiniMax 国内及国际、ElevenLabs、小米 MiMo、豆包语音、硅基流动 | [查看各平台音色和模型栏填写方式](https://wudong555.github.io/SillyTavern-Dialogue-Track/#providers) |
| OpenAI 兼容语音 | 需支持返回音频的 `/audio/speech` 接口。可配置本机服务 |

模型可用性、音色权限和费用以服务商为准。插件不附带密钥、订阅或音色素材。

<a id="faq"></a>

## 常见问题

<details>
<summary>为什么能分析，却没有声音或虚线？</summary>

先在「对白记录」检查是否显示「待分配」或「未定位」。前者需要核对角色名、别名和音色，后者需检查原文是否被正则或排版改写。代码块、链接和折叠内容会被跳过。点「只分析」不会预合成。浏览器拦截播放时，等合成完成后再点一次原句。

</details>

<details>
<summary>为什么换一张卡，之前的配音就找不到了？</summary>

默认的最近 100 条由所有聊天共享，配音和分析各计 100 条。常切换聊天可改用「按楼层距离」。三种策略都受全局容量上限约束。重要片段请先收藏并下载。[查看例子](https://wudong555.github.io/SillyTavern-Dialogue-Track/#cache)

</details>

<details>
<summary>如何避免重复扣费？</summary>

只启用一份扩展。优先在「缓存与收藏」回放已有音频。更换音色、修改台词或重做配音可能触发新请求。停止可以取消本地任务，远端已经受理的请求仍可能计费。出现超时先检查服务商记录。

</details>

<details>
<summary>Fish 登录失败，或担心扣到 API 余额？</summary>

使用 HTTPS 或本机 localhost，允许授权弹窗。选择「Fish Audio · 网页订阅」后检查登录团队。不要把网页订阅和开发者 API 混用。报价来源不明时可取消，核对团队额度后再试。[授权与费用说明](https://wudong555.github.io/SillyTavern-Dialogue-Track/#fish)

</details>

<details>
<summary>隐藏了悬浮球，或找不到插件入口？</summary>

在酒馆「扩展 → 对白线 → 打开设置」重新打开。没有这个入口时，检查扩展是否启用、文件夹是否套了两层、是否安装到了当前用户目录，再刷新页面。

</details>

## 数据和问题反馈

分析模型会收到启用的提示词、角色名和别名、待分析的回复以及启用的纠错示例。回复可能包含界面隐藏的文字。语音服务会收到台词、音色及语气等参数。[数据与限制](https://wudong555.github.io/SillyTavern-Dialogue-Track/#privacy)

密钥默认保存在当前标签页的会话存储中。启用「在本机记住密钥」后会明文保存在浏览器本地，同源脚本可读取。只在可信酒馆环境使用。

[反馈问题](https://github.com/WUDONG555/SillyTavern-Dialogue-Track/issues)时请写明插件和酒馆版本、设备与浏览器、服务及模型、复现步骤和脱敏报错。请用虚构台词举例，不要上传密钥、登录令牌、完整请求或私人聊天记录。
