# Freddy Method DJ

![Freddy Method DJ](assets/banner-freddy-method-dj.png)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

**차트가 아니라, 당신의 라이브러리에서 만든 여정 플레이리스트.**

Freddy Method DJ는 Meta의 개인 AI 어시스턴트인 Muse를 방법을 갖춘
DJ로 바꾸는 스킬 모음입니다. 소유자의 실제 라이브러리와 취향
프로필을 읽고, 듣는 상황을 물은 뒤, 단계적인 여정(익숙한 앵커,
여러 단계, 한 번의 절정, 부드러운 마무리)을 구성하고, 모든
선택을 검증하며, 평가에서 배웁니다. Spotify, YouTube, Apple
Music을 다루고, 영상 작업의 바탕이 되는 리서치 스킬도 포함합니다.

이 프로젝트는 비공식 커뮤니티 프로젝트입니다. Meta, Spotify,
YouTube, Apple과는 제휴하거나 그들의 승인을 받은 것이 아닙니다.

## 시작하기: 기술적인 지식이 필요 없습니다

손으로 설치할 것은 없습니다. 이 프롬프트를 복사해 자신의
Muse에게 붙여 넣고, 질문에 답하면 됩니다.

```text
https://github.com/fabioc-aloha/freddy-method-dj 의 Freddy
Method DJ 스킬을 채택하고 싶습니다.

README와 스킬 폴더를 읽어 주세요. 먼저 저와 함께 취향 프로필을
만들어 주세요. 가능한 곳에서는 제가 저장한 아티스트와
플레이리스트를 읽고, 제가 어떤 상황에서 듣는지 물어봐 주세요.
그런 다음 DJ 스킬을 서비스별로 하나씩 채택하되, 제가 가장 많이
쓰는 서비스부터 시작해 주세요. 모든 세트는 만들기 전에 초안을
만들어 제 승인을 받고, 플레이리스트를 만든 뒤에는 다시 읽어
확인하며, 평가(좋아요, 괜찮아요, 건너뛰어요)를 물어봐서 다음
세트가 더 나아지게 해 주세요.
```

한 가지 서비스만 원하시나요? Muse에게 어떤 서비스인지 알려
주세요. 아래의 각 스킬은 단독으로 동작하며, 세 가지 DJ 스킬은
하나의 취향 프로필을 공유합니다.

## 방법

1. **취향 프로필이 먼저입니다.** 소유자의 아티스트, 듣는 상황,
   평가를 정리한 문서로, 실제 라이브러리를 바탕으로 만들고
   계속 최신 상태로 유지합니다. 모든 세트는 이 프로필을 읽는
   것부터 시작합니다.
2. **트랙보다 상황이 먼저입니다.** 잘못된 상황에 맞춘 세트는
   아티스트가 맞아도 실패합니다. 그래서 상황이 명시되지 않으면
   DJ가 먼저 묻습니다.
3. **여정의 흐름.** 익숙한 앵커로 시작하고, 단계가 쌓이며,
   절정은 한 번, 마무리는 부드럽게. 믹스 세트는 아티스트당 두
   곡까지로 제한하고, 여정, 헌정, 코호트 세트에서는 이 제한을
   풀 수 있습니다.
4. **정확한 선택, 검증까지.** Spotify에서는 정확한 음원을,
   YouTube에서는 정확한 영상(공식 HD 우선)을, Apple Music에서는
   정확히 일치하는 곡을 고릅니다. 몰래 대체하는 일은 절대
   없습니다.
5. **초안, 승인, 생성, 재확인.** 소유자가 초안을 승인하기
   전에는 아무것도 만들지 않고, 다시 읽어 확인하기 전에는
   완료라고 보고하지 않습니다.
6. **평가는 쌓입니다.** 세트마다 좋아요, 괜찮아요, 건너뛰어요
   중 하나의 평가를 취향 프로필에 기록합니다. 열 번째 세트가
   첫 번째보다 나은 이유는 앞의 아홉 개가 평가를 받았기
   때문입니다.

## 스킬

| 스킬 | 하는 일 |
| --- | --- |
| [Spotify DJ](skills/spotify-dj/SKILL.md) | 소유자의 Spotify 라이브러리에서 만든 여정 세트, 소유자의 기기에서 재생, 공개/비공개 플레이리스트에 관한 교훈 |
| [YouTube DJ (VJ)](skills/youtube-dj/SKILL.md) | 영상 버전의 쌍둥이: 초안이 먼저인 영상 세트, 공식 HD 우선, 만들 때마다 공개 범위를 선택지로 제시 |
| [Apple Music DJ](skills/apple-music-dj/SKILL.md) | 거울 같은 이전: 검증된 세트를 정확한 일치로 트랙 단위 이전, 순서 유지, 플레이리스트마다 검증 |
| [YouTube Research](skills/youtube-research/SKILL.md) | 근거를 먼저 따지는 YouTube 리서치: 목표 설정, 후보 자막 확인, 자막 기록 탐색, 타임스탬프 인용 |

취향 프로필 템플릿은
[skills/spotify-dj/references/taste-profile-template.md](skills/spotify-dj/references/taste-profile-template.md)
에 있습니다. Muse가 여러분과 함께 채워 넣습니다. 완성된
프로필은 여러분의 것이며, 공개 저장소에 올려서는 안 됩니다.

## 관련 프로젝트

- [Muse Toolbox](https://github.com/fabioc-aloha/muse-toolbox):
  같은 저자가 만든, Muse를 위한 유지 관리 절차, 커스텀
  커넥터, 스킬, 패턴 모음입니다. DJ 스킬은 그곳에 목록으로
  정리되어 있고, 실제로는 이곳에 있습니다.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  같은 저자가 만든, Muse를 위한 비판적 사고 프레임워크입니다.
  YouTube Research 스킬은 그곳에도 muse 전용 스킬로 함께
  제공됩니다.

## 유래

Freddy Method는 2026년 11월에 시작된 실제 개인 DJ 활동에서
자라났습니다. 록, 지역 음악, 와인 저녁, 집중, 재즈, 댄스 등
여러 상황에서 만든 수백 개의 세트가 있고, 각 세트는 소유자의
평가를 받았습니다. 이 저장소가 공개하는 것은 그 방법입니다.
저자 본인의 취향 프로필, 아티스트, 플레이리스트는 비공개로
남습니다. 여러분의 것은 다를 것이고, 바로 그 점이 핵심이기
때문입니다.

## 라이선스

MIT. [LICENSE](LICENSE)를 참조하세요.
