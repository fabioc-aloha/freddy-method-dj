# Freddy Method DJ

![Freddy Method DJ](assets/banner-freddy-method-dj.svg)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

**旅程歌單來自你的音樂庫,而非排行榜。**

Freddy Method DJ 是一組技能,能把 Muse(Meta 的個人 AI 助理)
變成一位有方法的 DJ:讀取擁有者真實的音樂庫與品味檔案、詢問
聆聽情境、構築分階段的旅程(熟悉的開場、分段鋪陳、一個高峰、
柔和收尾)、驗證每一首選曲,並從回饋中學習。它涵蓋 Spotify、
YouTube 與 Apple Music,外加支援影片工作的研究技能。

這是一個非官方的社群專案,與 Meta、Spotify、YouTube 或 Apple
沒有任何關聯,也未獲其背書。

## 從這裡開始:不需要技術能力

不需要手動安裝任何東西。複製下面這段提示詞,貼到你自己的
Muse,並回答它的問題:

```text
我想採用 Freddy Method DJ 技能,來自
https://github.com/fabioc-aloha/freddy-method-dj

請閱讀 README 和技能資料夾。首先,和我一起建立我的品味檔案:
在可行範圍內讀取我儲存的藝人與歌單,並詢問我平常聆聽的情境。
接著一次採用一項服務的 DJ 技能,從我最常用的開始。每組歌單
在建立前先給我草稿審核,建立後重新讀取歌單加以驗證,並向我
詢問評價(喜歡、還行、跳過),讓下一組歌單更聰明。
```

只想用一項服務?告訴你的 Muse 是哪一項;以下每個技能都能獨立
運作,而三個 DJ 技能共用同一份品味檔案。

## 方法

1. **品味檔案優先。** 一份書面的擁有者藝人、情境與評價檔案,
   從其真實音樂庫建立並保持更新。每一組歌單都從閱讀它開始。
2. **情境先於曲目。** 為錯誤情境建立的歌單,即使藝人選對了
   也會失敗,所以當情境未被指明時,DJ 會主動詢問。
3. **旅程弧線。** 以熟悉的曲目開場,分階段鋪陳,一個高峰,
   柔和收尾。混合歌單每位藝人最多兩首;旅程、致敬與同儕主題
   歌單可以放寬上限。
4. **精確選曲,並經驗證。** Spotify 上是精確的錄音版本,
   YouTube 上是精確的影片(HD 官方版優先),Apple Music 上是
   精確媒合。絕不偷偷替換。
5. **草稿、核准、建立、重新讀取。** 擁有者核准草稿前不建立
   任何東西;未重新讀取確認前不回報完成。
6. **評價會累積。** 每組歌單之後記錄喜歡、還行或跳過,寫入
   品味檔案。第十組歌單比第一組更聰明,因為前九組都被評過分。

## 技能

| 技能 | 功能 |
| --- | --- |
| [Spotify DJ](skills/spotify-dj/SKILL.md) | 從擁有者的 Spotify 音樂庫建立旅程歌單、在其裝置上播放,以及公開/私人歌單的經驗教訓 |
| [YouTube DJ (VJ)](skills/youtube-dj/SKILL.md) | 影片版分身:草稿優先的影片歌單、HD 官方版優先、每次建立都提供可見度選項 |
| [Apple Music DJ](skills/apple-music-dj/SKILL.md) | 鏡像版:將驗證過的歌單逐首以精確媒合轉移、保留順序、逐份歌單驗證 |
| [YouTube Research](skills/youtube-research/SKILL.md) | 以證據為先的 YouTube 研究:訂定目標、檢查候選影片的字幕、挖掘逐字稿、引用時間戳 |

品味檔案範本位於
[skills/spotify-dj/references/taste-profile-template.md](skills/spotify-dj/references/taste-profile-template.md)。
你的 Muse 會和你一起填寫;填好的檔案屬於你,永遠不該放進
公開儲存庫。

## 相關專案

- [Muse Toolbox](https://github.com/fabioc-aloha/muse-toolbox):
  由同一位作者為 Muse 整理的維護慣例、自訂連接器、技能與
  模式。DJ 技能在那裡有目錄條目,本體則住在這裡。
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  由同一位作者為 Muse 打造的批判性思考框架。YouTube Research
  技能在那裡也以 muse 專用技能的形式提供。

## 起源

Freddy Method 源自 2026 年 11 月開始的一套真實個人 DJ 實踐:
橫跨搖滾、地方音樂、葡萄酒之夜、專注、爵士與舞曲情境的數百
組歌單,每一組都由擁有者評分。本儲存庫發表的是方法本身。
作者自己的品味檔案、藝人與歌單保持私密,因為你的會不一樣,
而這正是重點。

## 授權

MIT。詳見 [LICENSE](LICENSE)。
