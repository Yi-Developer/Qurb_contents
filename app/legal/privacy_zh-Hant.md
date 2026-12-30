# 隱私政策

最後更新：2026 年 12 月 30 日

本政策說明 Qurb 應用處理哪些資料、為什麼處理，以及你可以如何控制。應用由我一人開發和維護，因此本文中的“我”指開發者。

## 不使用帳戶

應用無需註冊即可使用。書籤、閱讀進度、收藏、所選城市、設定和已下載的檔案只儲存在你的手機上，我不會收到這些資料。

## 使用 Google 登入

如果你使用 Google 登入，我會透過 [Firebase Authentication](https://firebase.google.com/support/privacy)（Google）收到你的姓名、郵箱地址、頭像和帳戶 ID。我用它們來顯示你的個人資料，並在裝置之間同步你的資料。

## 同步

如果你登入，書籤、收藏的都阿和讚詞、喜愛的誦讀者和章節、閱讀進度以及設定（包括從清單中選擇的城市）會儲存在 Google 的雲端服務 Firebase 中。手機位置、麥克風聲音和你自己的宣禮音訊檔案不會傳送到那裡。登出時，書籤和進度會先存入雲端，再從手機中刪除。

## 位置資訊

權限僅用於確定你所在的城市，以計算禮拜時間和天房方向。應用只請求大致位置，並且只在開啟時使用。計算在手機上完成，我不會收到你的位置。城市名稱由手機的地理編碼服務提供，通常是 Google。你也可以不授權，直接從清單中選擇城市。

## 麥克風與背誦模式

在“背誦”模式中，應用會聆聽你憑記憶誦讀一章，並與經文進行核對。這需要使用麥克風：首次開啟該模式時應用會請求許可權，麥克風只在核對期間工作。你的聲音不會被儲存，也不會傳送給我。

- 如果你已下載識別模型（“背誦”模式中的按鈕，約 60 MB），誦讀會直接在你的手機上識別，無需聯網。該模型是 Tarteel AI 的 whisper-base-ar-quran（Apache-2.0 許可），從 [Hugging Face](https://huggingface.co/privacy) 下載。
- 在模型下載之前，會使用手機內建的語音識別（Android 上為 Google，iPhone 上為 Apple）。它可能會按照所屬公司的規則把音訊傳送到該公司的伺服器：[Google](https://policies.google.com/privacy)、[Apple](https://www.apple.com/legal/privacy/)。

## 通知

宣禮、成拜詞和提醒都在手機本機產生。需要精確鬧鐘權限，才能準時送達。

## 下載的文字和音訊

- 介面文字、阿拉伯文古蘭經及其譯文、都阿、讚詞、99 個尊名、新聞、宣禮聲音和本文件都從 [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) 和 [jsDelivr](https://www.jsdelivr.com/terms/privacy-policy-jsdelivr-net) 下載。
- 經文音訊從 [everyayah.com](https://everyayah.com) 載入；各章音訊和誦讀者列表來自 [mp3quran.net](https://mp3quran.net)。
- “背誦”模式的識別模型來自 [Hugging Face](https://huggingface.co/privacy)，僅在你下載時才會獲取。

這些服務會看到你的 IP 地址，與你開啟任何網站時一樣。我不會向它們提供關於你的任何其他資訊。

## 我不會做的事

- 我不展示廣告，也不使用廣告識別符號。
- 我不出售你的資料，也不為營銷目的提供給他人。

## 儲存與刪除

只要你還有帳戶，雲端資料就會保留。你可以在個人資料中刪除帳戶及這些資料。手機上的資料會隨應用一起刪除。權限可以在手機設定中撤回。

## 變更

如果本政策發生變化，新版本會出現在應用中，頁面頂部的日期也會更新。

## 聯絡方式

關於你的資料的問題：[yi.mutawir@gmail.com](mailto:yi.mutawir@gmail.com)

另請參閱[使用條款](terms)。
