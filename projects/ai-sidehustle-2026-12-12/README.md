# 하루 30분 확인만 하고 한 달 6,092만 원 (2026-12-12)

HyperFrames 프로젝트 · 9:16 세로형 1080×1920 · 30초 · 30fps

## 구성

| 구간 | 내용 |
| --- | --- |
| 0.0–3.6s | 훅 · "하루 30분 확인만 하고 한 달 6,092만 원" |
| 3.6–9.6s | 사례 1 · White Glove Content (Dylan N., 미국) |
| 9.6–15.6s | 사례 2 · Soundboost (Berkan Cesur, 튀르키예) |
| 15.6–21.6s | 사례 3 · PlugKit (Antoine Blanco) |
| 21.6–26.4s | 오늘 바로 할 것 · 내 채널 말고 남의 채널을 맡아라 |
| 26.4–30.0s | 결론 + 출처 |

## 근거 수치

| 사례 | 원문 표기 (검증 방식·갱신 시각) | 원화 환산 (1,319.60원/$) |
| --- | --- | --- |
| White Glove Content · Dylan N. (미국, 2026-04 창업, 2~5명, 부트스트랩) | TrustMRR 2026-12-11 17:25 갱신 · Stripe API 키 검증: 최근 30일 $46,169 · MRR $45,407 · 구독 376 · 누적 $374,766. 가격 Starter $54 / Growth $124 / Pro $284. 창업자 진술: 피크 MRR $49k(최고 $58k), 하루 30분 운영, 광고 $500/일로 축소 후 흑자 | 60,924,612원 (MRR 59,919,077원, 누적 494,541,214원) |
| Soundboost · Berkan Cesur (튀르키예 이스탄불, 2024-02 시작) | Starter Story 2026-12-09 인터뷰에서 Stripe·RevenueCat 대시보드 화면 공개(자체 공개 수치): 최근 30일 약 $46,000 · MRR 약 $38,000 · 유료 구독 약 3,200 · 누적 사용자 약 25만. 첫 21개월 누적 $80,000, 최근 4개월 $165,000 | 60,701,600원 (MRR 약 50,144,800원) |
| PlugKit · Antoine Blanco (2026-08 창업, 부트스트랩) | TrustMRR 2026-12-11 18:13 갱신 · Whop API 키 검증: 최근 30일 $17,549 · MRR $17,195 · 구독 327 · 누적 $26,664. 가격 $49/$97, ChatGPT·Claude 등 MCP 지원 AI로 SNS 운영 | 23,157,660원 (MRR 22,690,522원, 누적 35,185,814원) |

환율 기준: 2026-12-11 매매기준율 1,319.60원/USD (한국수출입은행 고시, 전일 대비 -0.40원).
12-12는 토요일이라 새 고시가 없어 12-11 값이 최신입니다.
금액은 모두 원문 표기이며 매출(revenue)이지 이익(profit)이 아닙니다.

화면에 함께 적은 단서:
- Soundboost는 TrustMRR에 등록되지 않아 제3자 검증이 아니라 창업자가 영상에서 직접 연 Stripe·RevenueCat 대시보드 수치입니다. "약"으로 적었습니다.
- White Glove Content는 2~5명 팀이며 1인 사례가 아닙니다. 매출의 상당 부분이 Meta 광고로 유입된 구독 매출입니다(창업자 진술).
- PlugKit의 30일 매출($17,549)과 MRR($17,195)이 거의 같아, 대부분 월 구독 결제입니다.

## 출처

- White Glove Content — TrustMRR 2026-12-11 17:25 갱신, Stripe API 검증: https://trustmrr.com/startup/white-glove-content
- Soundboost — Starter Story 2026-12-09: https://www.starterstory.com/stories/how-i-built-it-45k-month-ai-micro-saas / 앱: https://soundboost.ai/ / 창업자 X: https://x.com/berkan_cesur
- PlugKit — TrustMRR 2026-12-11 18:13 갱신, Whop API 검증: https://trustmrr.com/startup/plugkit
- 환율 — 한국수출입은행 2026-12-11 고시 1,319.60원: https://kospulse.com/%EC%8B%9C%EC%9E%A5/%EC%9B%90%EB%8B%AC%EB%9F%AC-%ED%99%98%EC%9C%A8/

## 실행

```bash
npx hyperframes preview    # 브라우저 미리보기
npx hyperframes render     # MP4 렌더
npx hyperframes check --json
```

폰트: Noto Sans KR(700/900)를 `assets/fonts/`에 포함했습니다. GSAP은 공식 예시처럼 CDN에서 불러옵니다.

## 검증

헤드리스 Chromium(1080×1920)으로 2.0s·6.5s·12.5s·18.5s·24.0s·29.2s 프레임을 렌더해
텍스트가 768px 본문 컬럼과 캔버스를 벗어나거나 겹치지 않는지 확인했습니다(위반 0건, 장면별 최대 우측 888px·최대 하단 1,219px, 기준 888/1,270).
폰트 로드 정상(`loaded`, 900 웨이트 확인), GSAP CDN 로드 정상, 페이지 오류 0건, 타임라인 30초·트윈 37개.
진행 바는 타임라인 시간과 일치(2.0s 51px, 12.5s 320px, 29.2s 747px)합니다.
선언한 변수 6개가 모두 화면 텍스트에 바인딩되어 있습니다.
기록·프레임: `_check/` (`report.json`, 장면 6장) — 저장소에는 커밋하지 않습니다.

## 영상 파일

`ai-sidehustle-2026-12-12.mp4` — 1080×1920 · 30초 · 30fps · H.264(crf18)/AAC 192k 스테레오 · 배경음악 포함 · 2.8MB
(같은 폴더에 함께 들어 있습니다)
