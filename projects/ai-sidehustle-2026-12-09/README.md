# 혼자 만든 AI로 한 달 3,828만 원 (2026-12-09)

HyperFrames 프로젝트 · 9:16 세로형 1080×1920 · 30초 · 30fps

## 구성

| 구간 | 내용 |
| --- | --- |
| 0.0–3.6s | 훅 · "혼자 만든 AI, 한 달에 3,828만 원" |
| 3.6–9.6s | 사례 1 · GETebook.ai (Bogdan Dragomir, 루마니아) |
| 9.6–15.6s | 사례 2 · The Marketing Vault (Daniel Pope, 미국) |
| 15.6–21.6s | 사례 3 · ColorCraft (John Kirby, 미국) |
| 21.6–26.4s | 오늘 바로 할 것 · 도구 말고 결과물을 판다 |
| 26.4–30.0s | 결론 + 출처 |

## 근거 수치

| 사례 | 원문 표기 (검증일) | 원화 환산 (1,315.20원/$) |
| --- | --- | --- |
| GETebook.ai · Bogdan Dragomir (루마니아, 2025-07 창업) | 2026-12-08 21:13 TrustMRR: 최근 30일 $29,108 · MRR $13,404 · 구독 280 · 누적 $192,218 · 1인·부트스트랩 | 38,282,842원 (MRR 17,628,941원) |
| The Marketing Vault · Daniel Pope (미국, 2026-03 출시, Be Known LLC) | 2026-10-31 기준 자체 신고: 월 총매출(gross sales) 약 $12,000 · 사용 업체 320+ · 앱서모 라이선스 147 (Indie Hackers 인터뷰 2026-12-03) | 15,782,400원 (결제 검증 수치 아님) |
| ColorCraft · John Kirby (미국, 2025-05 창업) | 2026-12-08 21:46 TrustMRR: 최근 30일 $4,863 · MRR $4,743 · 구독 222 · 누적 $11,902 · 1인·부트스트랩 | 6,395,818원 (MRR 6,237,994원) |

환율 기준: 2026-12-08 매매기준율 1,315.20원/USD (한국수출입은행 고시, 전일 대비 -2.10원).
12-09 고시는 아침 8시 전에 발표되지 않아 이 값이 최신입니다.
금액은 모두 원문 표기이며 매출(revenue)이지 이익(profit)이 아닙니다.

화면에 함께 적은 단서:
- GETebook.ai는 코딩을 못 하던 1인이 Claude·Lovable로 제작했습니다(제작 도구는 본인 서술).
- The Marketing Vault의 $12,000은 월 총매출 본인 신고치이고 결제 검증 수치가 아닙니다. 제작 비용은 약 $750, 첫 버전 제작 기간은 약 1개월입니다.
- ColorCraft는 매각 등록 상태이고, "10번 넘게 써 본 사람만 14.5% 결제"는 창업자가 공개한 퍼널 수치(본인 신고)입니다. 매출만 Stripe로 검증됩니다.

## 출처

- GETebook.ai · Bogdan Dragomir — TrustMRR 2026-12-08 21:13 갱신, Stripe 검증: https://trustmrr.com/startup/getebook-ai
- The Marketing Vault · Daniel Pope — Indie Hackers 2026-12-03 인터뷰: https://www.indiehackers.com/post/case-studies/reaching-12k-in-monthly-sales-by-building-with-ai-and-launching-on-appsumo-sdl6mYQYa7uPWk1CC8xn
- ColorCraft · John Kirby — TrustMRR 2026-12-08 21:46 갱신, Stripe 검증: https://trustmrr.com/startup/colorcraft
- ColorCraft 퍼널 분석 — Indie Hackers 2026-12-07: https://www.indiehackers.com/post/2-450-signups-1-373-tried-it-80-paid-one-solo-founders-funnel-and-the-0-005-image-he-d-been-rationing-xW6Zg7aH4cZdMS9vMG9g
- 환율 — 한국수출입은행 2026-12-08 고시 1,315.20원: https://kospulse.com/%EC%8B%9C%EC%9E%A5/%EC%9B%90%EB%8B%AC%EB%9F%AC-%ED%99%98%EC%9C%A8/

## 실행

```bash
npx hyperframes preview    # 브라우저 미리보기
npx hyperframes render     # MP4 렌더
npx hyperframes check --json
```

폰트: Noto Sans KR(700/900)를 `assets/fonts/`에 포함했습니다. GSAP은 공식 예시처럼 CDN에서 불러옵니다.

## 검증

헤드리스 Chromium(1080×1920)으로 2.0s·6.5s·12.5s·18.5s·24.0s·29.2s 프레임을 렌더해
텍스트가 캔버스와 768px 본문 컬럼을 벗어나지 않는지 확인했습니다(위반 0건, 장면별 최대 우측 832px·최대 하단 1226px, 기준 960/1248).
폰트 로드 정상(`loaded`, 900 웨이트 확인), GSAP CDN 로드 정상, 페이지 오류 0건, 타임라인 30초·31트윈.
선언한 변수 6개가 모두 화면 텍스트에 바인딩되어 있습니다.
기록·프레임: `_check/` (`report.json`, 장면 6장, 전환 3장).

## 영상 파일

`ai-sidehustle-2026-12-09.mp4` — 1080×1920 · 30초 · 30fps · H.264(crf18)/AAC 192k 스테레오 · 배경음악 포함 · 2.7MB
(같은 폴더에 함께 들어 있습니다)
