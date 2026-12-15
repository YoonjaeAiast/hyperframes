# AI가 잘라 올린 영상으로 한 달 4,276만 원 (2026-12-10)

HyperFrames 프로젝트 · 9:16 세로형 1080×1920 · 30초 · 30fps

## 구성

| 구간 | 내용 |
| --- | --- |
| 0.0–3.6s | 훅 · "AI가 잘라 올린 영상 하나로 4,276만 원" |
| 3.6–9.6s | 사례 1 · EasySlice AI (Soren Skarsgard, 미국) |
| 9.6–15.6s | 사례 2 · TonePerfect (창업자 비공개, 1인) |
| 15.6–21.6s | 사례 3 · Krumzi (Andrei Terteci) |
| 21.6–26.4s | 오늘 바로 할 것 · 만든 쇼츠에 자동 컷만 붙인다 |
| 26.4–30.0s | 결론 + 출처 |

## 근거 수치

| 사례 | 원문 표기 (검증일) | 원화 환산 (1,316.80원/$) |
| --- | --- | --- |
| EasySlice AI · Soren Skarsgard (미국, 2025-09 창업) | 2026-12-09 17:15 TrustMRR: 최근 30일 $32,474 · MRR $12,814 · 구독 372 · 누적 $157,102 · 1인·부트스트랩 · Whop API 검증 | 42,761,763원 (MRR 16,873,475원, 누적 2억 687만 원) |
| TonePerfect (창업자 비공개, 2026-02 창업) | 2026-12-09 19:27 TrustMRR: 최근 30일 $17,214 · MRR $5,225 · 구독 577 · 누적 $77,645 · 사용자 약 7만 · 1인·부트스트랩 · RevenueCat API 검증 | 22,667,395원 (MRR 6,880,280원, 누적 1억 224만 원) |
| Krumzi · Andrei Terteci (2023-05 창업) | 2026-12-09 18:58 TrustMRR: 최근 30일 $2,763 · MRR $2,340 · 구독 79 · 누적 $12,032 · 1인·부트스트랩 · Polar API 검증 · 현재 매각 등록 | 3,638,318원 (MRR 3,081,312원, 누적 1,584만 원) |

환율 기준: 2026-12-09 매매기준율 1,316.80원/USD (한국수출입은행 고시, 전일 대비 +1.60원).
12-10 고시는 아침 8시 전에 발표되지 않아 이 값이 최신입니다.
금액은 모두 원문 표기이며 매출(revenue)이지 이익(profit)이 아닙니다.

화면에 함께 적은 단서:
- EasySlice AI의 결제 검증은 Stripe가 아니라 Whop API로 이뤄집니다(구독 판매 채널이 Whop).
- TonePerfect는 창업자 실명이 공개되지 않아 "창업자 비공개"로 표기했습니다. 매출은 RevenueCat으로 검증됩니다.
- Krumzi는 제품 완성도(3,700+ 커밋, 14,000+ 자동 테스트)에 비해 신규 결제가 월 20건에서 정체된 상태로 매각 등록되어 있습니다. 창업자 본인 서술입니다.

## 출처

- EasySlice AI · Soren Skarsgard — TrustMRR 2026-12-09 17:15 갱신, Whop 검증: https://trustmrr.com/startup/easyslice-ai-llc
- TonePerfect — TrustMRR 2026-12-09 19:27 갱신, RevenueCat 검증: https://trustmrr.com/startup/toneperfect
- Krumzi · Andrei Terteci — TrustMRR 2026-12-09 18:58 갱신, Polar 검증: https://trustmrr.com/startup/krumzi
- 환율 — 한국수출입은행 2026-12-09 고시 1,316.80원: https://kospulse.com/%EC%8B%9C%EC%9E%A5/%EC%9B%90%EB%8B%AC%EB%9F%AC-%ED%99%98%EC%9C%A8/

## 실행

```bash
npx hyperframes preview    # 브라우저 미리보기
npx hyperframes render     # MP4 렌더
npx hyperframes check --json
```

폰트: Noto Sans KR(700/900)를 `assets/fonts/`에 포함했습니다. GSAP은 공식 예시처럼 CDN에서 불러옵니다.

## 검증

헤드리스 Chromium(1080×1920)으로 2.0s·6.5s·12.5s·18.5s·24.0s·29.2s 프레임을 렌더해
텍스트가 768px 본문 컬럼과 캔버스를 벗어나거나 겹치지 않는지 확인했습니다(위반 0건, 장면별 최대 우측 888px·최대 하단 1,267px, 기준 888/1,270).
폰트 로드 정상(`loaded`, 900 웨이트 확인), GSAP CDN 로드 정상, 페이지 오류 0건, 타임라인 30초.
선언한 변수 6개가 모두 화면 텍스트에 바인딩되어 있습니다.
기록·프레임: `_check/` (`report.json`, 장면 6장) — 저장소에는 커밋하지 않습니다.

## 영상 파일

`ai-sidehustle-2026-12-10.mp4` — 1080×1920 · 30초 · 30fps · H.264(crf18)/AAC 192k 스테레오 · 배경음악 포함 · 2.9MB
(같은 폴더에 함께 들어 있습니다)
