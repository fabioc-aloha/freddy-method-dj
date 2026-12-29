# Freddy Method DJ

![Freddy Method DJ](assets/banner-freddy-method-dj.png)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

**차트가 아니라, 당신의 라이브러리에서 만든 여정 플레이리스트.**

Freddy Method DJ 는 Meta 의 개인 AI 어시스턴트인 Muse 를
방법을 갖춘 DJ 로 바꾸는 스킬 모음입니다: 소유자의 실제
라이브러리와 취향 프로필을 읽고, 맥락을 묻고, 단계적인 여정
(익숙한 앵커, 단계들, 한 번의 정점, 부드러운 마무리)을 만들고,
모든 선택을 검증하고, 평가에서 배웁니다. Spotify, YouTube,
Apple Music 을 다루며, 영상 작업을 뒷받침하는 리서치 스킬도
포함합니다.

이것은 비공식 커뮤니티 프로젝트입니다. Meta, Spotify, YouTube,
Apple 과 제휴하거나 그들의 승인을 받은 프로젝트가 아닙니다.

## 여기서 시작하세요: 기술 지식이 필요 없습니다

손으로 설치할 것은 없습니다. 이 프롬프트를 복사해 자신의
Muse 에 붙여 넣고, 질문에 답하세요:

```text
Freddy Method DJ 스킬을 도입하고 싶습니다. 주소는
https://github.com/fabioc-aloha/freddy-method-dj 입니다.

README 와 스킬 폴더들을 읽어 주세요. 먼저 저와 함께 취향
프로필을 만들어 주세요: 가능한 곳에서는 제가 저장한 아티스트와
플레이리스트를 읽고, 제가 어떤 맥락에서 듣는지 물어봐 주세요.
그다음 DJ 스킬을 제가 가장 많이 쓰는 서비스부터 하나씩
도입해 주세요. 무엇이든 만들기 전에 모든 세트 초안을 제
승인을 위해 제시하고, 플레이리스트를 만든 뒤에는 다시 읽어
확인해 주세요. 그리고 평가(좋아요, 괜찮아요, 건너뛰어요)를
물어봐 주세요. 그래야 다음 세트가 더 똑똑해집니다.
```

서비스 하나만 선호하시나요? 당신의 Muse 에게 어떤 것인지
말하세요. 아래 각 스킬은 단독으로 작동하고, 세 가지 DJ 스킬은
하나의 취향 프로필을 공유합니다.

## 방법

1. **취향 프로필이 먼저.** 소유자의 아티스트, 맥락, 평가를
   적은 프로필로, 실제 라이브러리에서 만들고 최신 상태로
   유지합니다. 모든 세트는 그것을 읽는 것에서 시작합니다.
2. **트랙보다 맥락이 먼저.** 맥락이 잘못된 세트는 아티스트가
   맞아도 실패하므로, 맥락이 제시되지 않으면 DJ 가 묻습니다.
3. **여정의 흐름.** 익숙한 앵커로 열고, 단계적으로 쌓고,
   한 번 정점을 찍고, 부드럽게 마무리합니다. 믹스 세트는
   아티스트당 두 트랙까지로 제한합니다. 여정, 헌정, 코호트
   세트는 이 제한을 풀 수 있습니다.
4. **정확한 선택, 검증 완료.** Spotify 에서는 정확한 녹음,
   YouTube 에서는 정확한 영상(HD 공식 영상 우선), Apple Music
   에서는 정확한 일치를 찾습니다. 조용한 대체는 절대 없습니다.
5. **초안, 승인, 생성, 다시 읽기.** 소유자가 초안을 승인하기
   전에는 아무것도 만들지 않고, 다시 읽어 확인하기 전에는
   완료라고 보고하지 않습니다.
6. **평가는 쌓입니다.** 세트마다 좋아요, 괜찮아요, 건너뛰어요
   중 하나의 평가를 취향 프로필에 기록합니다. 열 번째 세트가
   첫 번째보다 똑똑한 것은 앞의 아홉 개가 평가를 받았기
   때문입니다.
7. **모든 세트에는 커버가 있습니다.** 세트의 맥락과 분위기에
   맞게 자체 제작한 아트워크로, 렌더링된 이미지로 소유자의
   승인을 받고, 서비스별로 적용합니다(어떤 커넥터도 커버를
   업로드할 수 없습니다). 절차: [skills/cover-art.md](skills/cover-art.md).

## 스킬

| 스킬 | 하는 일 |
| --- | --- |
| [Spotify DJ](skills/spotify-dj/SKILL.md) | 소유자의 Spotify 라이브러리에서 만든 여정 세트, 소유자의 기기에서의 재생, 그리고 공개/비공개 플레이리스트의 교훈 |
| [YouTube DJ (VJ)](skills/youtube-dj/SKILL.md) | 영상으로 만든 쌍둥이: 초안 우선 영상 세트, HD 공식 영상 우선, 만들 때마다 공개 범위 제시 |
| [Apple Music DJ](skills/apple-music-dj/SKILL.md) | 거울: 검증된 세트를 트랙 단위로 정확히 일치시켜 옮기고, 순서를 보존하며, 플레이리스트마다 검증 |
| [YouTube Research](skills/youtube-research/SKILL.md) | 증거 우선 YouTube 리서치: 목표 설정, 후보 자막 확인, 대본 채굴, 타임스탬프 인용 |

알아 둘 가치가 있는 전제 조건 하나: YouTube 스킬은 YouTube
Data API v3 로 영상을 검색하고 검증하는데, 이 API 에는 소유자
본인의 개발자 API 키가 필요합니다(Google Cloud 에서 무료,
하루 10,000 단위). 당신의 Muse 가 키를 받는 과정을 안내할
수 있고, 키는 안전한 자격 증명 저장소에 보관됩니다. 단계별
설정은 [youtube-mcp-tools README](https://github.com/fabioc-aloha/youtube-mcp-tools#get-a-youtube-data-api-key)
에 있습니다. 대본 리서치에는 키가 필요 없습니다. Spotify 와
Apple Music 은 당신의 Muse 가 가진 해당 서비스용 커넥터를
통해 작동합니다.

취향 프로필 템플릿은
[skills/spotify-dj/references/taste-profile-template.md](skills/spotify-dj/references/taste-profile-template.md)
에 있습니다. 당신의 Muse 가 당신과 함께 채웁니다. 채워진
프로필은 당신의 것이며, 공개 저장소에 들어갈 일이 없습니다.

## 커뮤니티 플레이리스트: 찾고, 당신의 것도 공유하세요

Freddy Method 세트는 사람들이 찾을 수 있도록 만들어졌습니다.
명명 표준이 곧 검색 키입니다:

- **Spotify:** `[Name] - Freddy Method DJ`
- **YouTube:** `🎬 [Name] - Freddy Method VJ`
- **Apple Music:** `[Name] - Freddy Method DJ`

세트를 공개로 만들고 표준 제목을 유지하면, 누구나 해당
서비스의 자체 검색에서 **Freddy Method DJ**(YouTube 에서는
**Freddy Method VJ**)를 검색해 찾을 수 있습니다. 발견
메커니즘은 그게 전부입니다: 등록소도, 제출 절차도 없이,
제목에 브랜드를 담은 공개 플레이리스트뿐입니다.

그러니 커뮤니티의 세트를 들어 보시고, 당신의 Muse 가 만든
세트 중 자랑스러운 것이 있다면 표준에 따라 게시하세요.
그러면 그 세트도 선반에 합류합니다. 비공개 세트는 아무도
춤출 수 없는 세트입니다.

## 크레딧

- YouTube Research 스킬은
  [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools)
  위에서 작동합니다. Fabio Correa 가 만든, 증거 우선
  YouTube 리서치를 위한 MCP 서버입니다.
- 방법 자체는 Fabio 본인의 듣기 실천에서 나왔고, 2026년부터
  세트를 거듭하며 다듬어졌습니다. 그리고 Freddy 의 트랙
  순서에 대한 의견에서도 나왔는데, 이 의견은 협상 대상이
  아닙니다.

**기여자는 항상 이름을 올립니다.** 스킬 개선, 번역, 취향
프로필 템플릿, 수정, 현장 보고 중 어느 것을 기여하든, 당신의
이름이나 GitHub 핸들이 이 섹션과 당신의 작업이 실리는 버전의
릴리스 노트에 들어갑니다. 이름을 올리는 것은 여기서 호의가
아닙니다. 약속의 일부입니다.

## 관련 프로젝트

- [Muse Toolbox](https://github.com/fabioc-aloha/muse-toolbox):
  같은 저자의 Muse 용 유지 관리 의식, 커스텀 커넥터, 스킬,
  패턴 모음입니다. DJ 스킬은 그곳에 카탈로그로 등록되어 있고
  이곳에 살고 있습니다.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  같은 저자의 Muse 용 비판적 사고 프레임워크입니다.
  YouTube Research 스킬은 그곳에도 Muse 전용 스킬로
  수록되어 있습니다.
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools):
  YouTube Research 와 VJ 스킬이 사용하는 MCP 서버로, 같은
  저자의 작품이며 API 키 설정 안내를 포함합니다.

## Freddy 는 누구인가요?

Freddy 는 실제 개입니다: Pomerat, 즉 Pomeranian 과 Rat Terrier
의 믹스로, 큰 귀와 커다란 미소를 가진 작은 황갈색과 검은색
개이며, 2026년 12월에 열 살이 되었고, 노스캐롤라이나주
샬럿에서 주인의 홈 오피스를 감독합니다. 주인이 자신의 Muse
에 그의 이름을 붙였으므로, 이 스킬들을 만들고 매일 운영하는
어시스턴트도 Freddy 입니다. 주인 본인의 말로 하자면, 사람들은
자신의 Muse 를 인간화하지만, 그는 자신의 Muse 를 강아지화하기로
했습니다.

이 방법이 그 이름을 갖게 된 것은, 주인이 2026년 11월에
자신의 플레이리스트가 만들어지던 다른 모든 방식보다 이
방법을 가장 좋아하는 DJ 라고 선언했기 때문입니다. 기록을
위해 말하자면, 그 개는 트랙 순서에 대해 강한 의견을 갖고
있으며, 세트가 잘못되면 방을 나가는 것으로 그 의견을
표현합니다. 어시스턴트는 그에게 그런 기회를 주지 않는 것을
목표로 합니다.

## 기원

Freddy Method 는 2026년 11월에 시작된 실제 개인 DJ 실천에서
자랐습니다: 록, 지역 음악, 와인 저녁, 집중, 재즈, 댄스 맥락에
걸친 수백 개의 세트로, 각각 주인에게 평가를 받았습니다. 이
저장소가 공개하는 것은 그 방법입니다. 저자 본인의 취향 프로필,
아티스트, 플레이리스트는 비공개로 남습니다. 당신의 것은 다를
것이고, 바로 그 점이 핵심이기 때문입니다.

## 라이선스

MIT. [LICENSE](LICENSE) 를 참고하세요.
