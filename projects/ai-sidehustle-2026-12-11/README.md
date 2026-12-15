# 스텐실 한 장 30초로 줄여 한 달 7,612만 원 (2026-12-11)

HyperFrames 프로젝트 · 9:16 세로형 1080×1920 · 30초 · 30fps

## 구성

| 구간 | 내용 |
| --- | --- |
| 0.0–3.6s | 훅 · "스텐실 한 장 30초로 줄여 한 달 7,612만 원" |
| 3.6–9.6s | 사례 1 · Stencil AI (Simon Turkovič, 슬로베니아) |
| 9.6–15.6s | 사례 2 · Mirr (Dylan Park, 한국 대전) |
| 15.6–21.6s | 사례 3 · Imposter AI (Tomi Arakaki, 미국) |
| 21.6–26.4s | 오늘 바로 할 것 · 한 직업의 한 단계만 자동화 |
| 26.4–30.0s | 결론 + 출처 |

## 근거 수치

| 사례 | 원문 표기 (검증일) | 원화 환산 (1,320.00원/$) |
| --- | --- | --- |
| Stencil AI · Simon Turkovič (슬로베니아, 2026-01 창업) | 2026-12-10 18:17 TrustMRR: 최근 30일 $57,666 · MRR $48,697 · 구독 1,759 · 누적 $531,110 · 1인·부트스트랩 · RevenueCat API 검증 | 76,119,120원 (MRR 64,280,040원, 누적 7억 106만 원) |
| Mirr · Dylan Park (한국 대전, 2025-04 시작, 1인) | Indie Hackers 제품 페이지(2026-12-11 확인): 최근 30일 $75.7K · Stripe 검증 · 2026-11 $57.4K / TrustMRR(Polar, 2026-12-10 21:24): 최근 30일 $1,754 · MRR $1,701 · 구독 66 · 누적 $63,764 | Stripe 99,924,000원 / Polar 2,315,280원 / 합산 약 1억 222만 원 |
| Imposter AI · Tomi Arakaki (미국, 2025-12 창업, 팀 2~5명) | 2026-12-10 22:22 TrustMRR: 최근 30일 $19,541 · MRR $20,392 · 구독 5,735 · 누적 $271,000 · RevenueCat API 검증 · 매각 추진 중 | 25,794,120원 (MRR 26,917,440원, 누적 3억 5,772만 원) |

환율 기준: 2026-12-10 매매기준율 1,320.00원/USD (한국수출입은행 고시, 전일 대비 +3.20원).
12-11 고시는 아침 8시 전에 발표되지 않아 이 값이 최신입니다.
금액은 모두 원문 표기이며 매출(revenue)이지 이익(profit)이 아닙니다.

화면에 함께 적은 단서:
- Mirr의 $75.7K는 Indie Hackers가 Stripe 데이터로 검증한 "최근 30일" 매출이며, 백 단위로 반올림된 표기입니다. TrustMRR의 Polar 계정 매출($1,754)은 창구가 달라 따로 적었습니다.
- Imposter AI는 팀 2~5명으로, 1인 사례가 아닙니다. 창업자가 "다음 프로젝트 자본을 위해 매각 중"이라고 적어 두었습니다.
- Stencil AI의 누적 매출은 2026년 한 해에 만든 값입니다(2026-01 창업).

## 출처

- Stencil AI · Simon Turkovič — TrustMRR 2026-12-10 18:17 갱신, RevenueCat API 검증: https://trustmrr.com/startup/stencil-ai
- Mirr · Dylan Park — Indie Hackers 제품 페이지(Stripe 검증, 2026-12-11 확인): https://www.indiehackers.com/product/mirr / TrustMRR Mirra(Polar 검증, 2026-12-10 21:24): https://trustmrr.com/startup/mirra-1 / 배경 기사 2026-12-08: https://www.indiehackers.com/post/numbers/mirr-doubled-stalled-for-five-months-then-took-off-again-mZgmj11l702Mz2Sx7ouj
- Imposter AI · Tomi Arakaki — TrustMRR 2026-12-10 22:22 갱신, RevenueCat API 검증: https://trustmrr.com/startup/imposter-ai
- 환율 — 한국수출입은행 2026-12-10 고시 1,320.00원: https://kospulse.com/%EC%8B%9C%EC%9E%A5/%EC%9B%90%EB%8B%AC%EB%9F%AC-%ED%99%98%EC%9C%A8/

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
선언한 변수 6개가 모두 화면 텍스트에 바인딩되어 있습니다.
기록·프레임: `_check/` (`report.json`, 장면 6장) — 저장소에는 커밋하지 않습니다.

## 영상 파일

`ai-sidehustle-2026-12-11.mp4` — 1080×1920 · 30초 · 30fps · H.264(crf18)/AAC 192k 스테레오 · 배경음악 포함 · 2.5MB
(같은 폴더에 함께 들어 있습니다)
