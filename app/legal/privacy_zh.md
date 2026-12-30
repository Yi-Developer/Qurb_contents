# 隐私政策

最后更新：2026 年 12 月 30 日

本政策说明 Qurb 应用处理哪些数据、为什么处理，以及你可以如何控制。应用由我一人开发和维护，因此本文中的“我”指开发者。

## 不使用账户

应用无需注册即可使用。书签、阅读进度、收藏、所选城市、设置和已下载的文件只保存在你的手机上，我不会收到这些数据。

## 使用 Google 登录

如果你使用 Google 登录，我会通过 [Firebase Authentication](https://firebase.google.com/support/privacy)（Google）收到你的姓名、邮箱地址、头像和账户 ID。我用它们来显示你的个人资料，并在设备之间同步你的数据。

## 同步

如果你登录，书签、收藏的都阿和赞词、喜爱的诵读者和章节、阅读进度以及设置（包括从列表中选择的城市）会保存在 Google 的云服务 Firebase 中。手机位置、麦克风声音和你自己的宣礼音频文件不会发送到那里。退出登录时，书签和进度会先存入云端，再从手机中删除。

## 位置信息

权限仅用于确定你所在的城市，以计算礼拜时间和天房方向。应用只请求大致位置，并且只在打开时使用。计算在手机上完成，我不会收到你的位置。城市名称由手机的地理编码服务提供，通常是 Google。你也可以不授权，直接从列表中选择城市。

## 麦克风与背诵模式

在“背诵”模式中，应用会聆听你凭记忆诵读一章，并与经文进行核对。这需要使用麦克风：首次开启该模式时应用会请求权限，麦克风只在核对期间工作。你的声音不会被保存，也不会发送给我。

- 如果你已下载识别模型（“背诵”模式中的按钮，约 60 MB），诵读会直接在你的手机上识别，无需联网。该模型是 Tarteel AI 的 whisper-base-ar-quran（Apache-2.0 许可），从 [Hugging Face](https://huggingface.co/privacy) 下载。
- 在模型下载之前，会使用手机内置的语音识别（Android 上为 Google，iPhone 上为 Apple）。它可能会按照所属公司的规则把音频发送到该公司的服务器：[Google](https://policies.google.com/privacy)、[Apple](https://www.apple.com/legal/privacy/)。

## 通知

宣礼、成拜词和提醒都在手机本地生成。需要精确闹钟权限，才能准时送达。

## 下载的文本和音频

- 界面文字、阿拉伯文古兰经及其译文、都阿、赞词、99 个尊名、新闻、宣礼声音和本文件都从 [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) 和 [jsDelivr](https://www.jsdelivr.com/terms/privacy-policy-jsdelivr-net) 下载。
- 经文音频从 [everyayah.com](https://everyayah.com) 加载；各章音频和诵读者列表来自 [mp3quran.net](https://mp3quran.net)。
- “背诵”模式的识别模型来自 [Hugging Face](https://huggingface.co/privacy)，仅在你下载时才会获取。

这些服务会看到你的 IP 地址，与你打开任何网站时一样。我不会向它们提供关于你的任何其他信息。

## 我不会做的事

- 我不展示广告，也不使用广告标识符。
- 我不出售你的数据，也不为营销目的提供给他人。

## 保存与删除

只要你还有账户，云端数据就会保留。你可以在个人资料中删除账户及这些数据。手机上的数据会随应用一起删除。权限可以在手机设置中撤回。

## 变更

如果本政策发生变化，新版本会出现在应用中，页面顶部的日期也会更新。

## 联系方式

关于你的数据的问题：[yi.mutawir@gmail.com](mailto:yi.mutawir@gmail.com)

另请参阅[使用条款](terms)。
