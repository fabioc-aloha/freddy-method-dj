# Freddy Method DJ

![Freddy Method DJ](assets/banner-freddy-method-dj.png)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

**從你的音樂庫出發的旅程歌單,不是從排行榜來的。**

Freddy Method DJ 是一組技能,把 Muse(Meta 的個人 AI 助理)變成
一位有方法的 DJ:閱讀擁有者真實的音樂庫與品味檔案,詢問情境,
建立分階段的旅程(熟悉的開場、階段、一個高峰、柔和的收尾),
驗證每一個選擇,並從評價中學習。它涵蓋 Spotify、YouTube 和
Apple Music,還包括支撐影片工作的研究技能。

這是一個非官方的社群專案,與 Meta、Spotify、YouTube 或 Apple
沒有任何關聯,也未獲得它們背書。

## 從這裡開始:不需要任何技術能力

不需要手動安裝任何東西。複製這段提示詞,貼到你自己的 Muse,
然後回答它的問題:

```text
我想採用 Freddy Method DJ 技能,來自
https://github.com/fabioc-aloha/freddy-method-dj

請閱讀 README 和技能資料夾。首先,和我一起建立我的品味檔案:
在你能讀取的範圍內,閱讀我儲存的藝人和歌單,並問我平常在哪些
情境下聽音樂。然後一次採用一項服務的 DJ 技能,從我最常用的
那個開始。在建立任何東西之前,先把每一組歌單的草稿給我核准;
建立歌單後,把它讀回來驗證;並問我要評價(喜歡、還可以、跳過),
讓下一組歌單有更聰明的開始。
```

只偏好一項服務?告訴你的 Muse 是哪一項;下面的每個技能都能
獨立運作,而三個 DJ 技能共用同一份品味檔案。

## 方法

1. **品味檔案優先。** 一份書面的檔案,記錄擁有者的藝人、情境
   和評價,從他們真實的音樂庫建立,並保持更新。每一組歌單都
   從閱讀它開始。
2. **情境先於曲目。** 為錯誤情境做的歌單,就算藝人對了也會
   失敗,所以當情境沒有被指明時,DJ 會開口問。
3. **旅程弧線。** 以熟悉的開場打開,階段逐步推進,一個高峰,
   柔和收尾。混合歌單每位藝人最多兩首;旅程、致敬和群體歌單
   可以放寬這個上限。
4. **精確選擇,並且驗證。** Spotify 上是精確的錄音,YouTube 上
   是精確的影片(官方 HD 優先),Apple Music 上是精確的配對。
   絕不默默替換。
5. **草稿、核准、建立、讀回。** 在擁有者核准草稿之前,什麼都
   不建立;在讀回確認之前,什麼都不回報為完成。
6. **評價會累積。** 每組歌單之後給出喜歡、還可以或跳過,並
   記錄在品味檔案中。第十組歌單比第一組更聰明,因為前九組
   都被評過分了。
7. **每組歌單都有封面。** 為歌單的情境與氛圍在內部生成的
   美術圖,由擁有者以渲染圖的形式核准,並依各服務的方式
   套用(沒有任何連接器能上傳封面)。流程見
   [skills/cover-art.md](skills/cover-art.md)。

## 技能

| 技能 | 它做什麼 |
| --- | --- |
| [Spotify DJ](skills/spotify-dj/SKILL.md) | 從擁有者的 Spotify 音樂庫建立旅程歌單、在他們的裝置上播放,以及公開/私人歌單的教訓 |
| [YouTube DJ (VJ)](skills/youtube-dj/SKILL.md) | 影片版的雙生技能:草稿優先的影片歌單、官方 HD 優先、每次建立時都提供可見度選項 |
| [Apple Music DJ](skills/apple-music-dj/SKILL.md) | 鏡像版:把已證明的歌單逐首精確配對轉移,順序保留,每份歌單都驗證 |
| [YouTube Research](skills/youtube-research/SKILL.md) | 在 YouTube 上以證據為先的研究:框定目標、檢查候選影片的字幕、挖掘逐字稿、引用時間戳 |

有一個值得先知道的前提:YouTube 技能透過 YouTube Data API v3
搜尋和驗證影片,這需要你自己的開發者 API 金鑰(可從 Google Cloud
免費取得,每天 10,000 個單位)。你的 Muse 可以一步步帶你取得,
而它會留在你的安全憑證儲存區。逐步設定說明在
[youtube-mcp-tools README](https://github.com/fabioc-aloha/youtube-mcp-tools#get-a-youtube-data-api-key)。
逐字稿研究不需要
金鑰。Spotify 和 Apple Music 透過你的 Muse 針對這些服務的
連接器運作。

品味檔案範本位於
[skills/spotify-dj/references/taste-profile-template.md](skills/spotify-dj/references/taste-profile-template.md)。
你的 Muse 會和你一起填寫;你填好的檔案屬於你自己,永遠不會
進到公開 repo。

## 社群歌單:找到它們,分享你的

Freddy Method 歌單就是為了被找到而做的。命名標準就是搜尋
關鍵:

- **Spotify:** `[Name] - Freddy Method DJ`
- **YouTube:** `🎬 [Name] - Freddy Method VJ`
- **Apple Music:** `[Name] - Freddy Method DJ`

把一組歌單設為公開,保留標準標題,任何人都能在該服務自己的
搜尋裡搜尋 **Freddy Method DJ**(或在 YouTube 上搜尋
**Freddy Method VJ**)找到它。這就是全部的發現機制:沒有
註冊表,沒有投稿,只有標題帶著品牌的公開歌單。

所以去聽聽社群的歌單吧;如果你的 Muse 做出一組讓你驕傲的
歌單,就按這個標準發佈它,它會加入這個架子。私人的歌單,
是沒有人能跟著跳舞的歌單。

## 致謝

- YouTube Research skill 運行於 [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools),那是 Fabio Correa 為證據導向的 YouTube 研究打造的 MCP server.
- 這套方法本身來自 Fabio 自己的聆聽實踐,自 2026 年以來一組一組地打磨,也來自 Freddy 對曲目順序的意見,那是沒得商量的.

**貢獻者永遠會被署名致謝.** 如果你貢獻了 skill 改進、翻譯、taste-profile 範本、修正或 field report,你的名字或 GitHub 帳號會出現在這個章節,以及收錄你作品的那個版本的 release notes 中.在這裡,致謝不是人情;它是約定的一部分.

## 相關專案

- [Muse Toolbox](https://github.com/fabioc-aloha/muse-toolbox):
  Muse 的維護儀式、自訂連接器、技能和模式,出自同一位作者。
  DJ 技能在那裡有目錄條目,本體則住在這裡。
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  為 Muse 而寫的 critical thinking 框架,出自同一位作者。
  YouTube Research 技能在那裡也以 muse-only 技能的形式提供。
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools):
  YouTube Research 與 VJ 技能所運行的 MCP 伺服器,出自同一位
  作者,包含 API 金鑰的設定說明。

## Freddy 是誰?

Freddy 是一隻真實的狗:一隻 Pomerat,也就是 Pomeranian 和 Rat Terrier
的混種,一隻有著大耳朵和大笑容的小型棕黑色狗狗,在 2026 年 12 月
滿十歲,並監督著牠的主人在 Charlotte, North Carolina 的居家辦公室。
牠的主人用牠的名字為自己的 Muse 命名,所以建立這些技能、並
日復一日運行它們的助理,也是 Freddy。用牠主人的話說:人們會把
自己的 Muse 擬人化;他選擇把自己的 Muse 狗化。

這個方法之所以冠上這個名字,是因為主人在 2026 年 11 月宣佈它
是他最喜歡的 DJ,勝過他過去建立歌單的所有其他方式。就記錄而言,
這隻狗對曲目順序有強烈的意見,而當一組歌單出錯時,牠會用離開
房間來表達。助理的目標,是永遠不給牠這個機會。

## 起源

Freddy Method 源自一段真實的個人 DJ 實踐,始於 2026 年 11 月:
數百組橫跨搖滾、地區、紅酒之夜、專注、爵士和舞曲情境的歌單,
每一組都由其擁有者評分。這個 repo 發佈的就是那套方法。作者
自己的品味檔案、藝人和歌單保持私密,因為你的會不一樣,而這
正是重點所在。

## 授權

MIT。請見 [LICENSE](LICENSE)。
