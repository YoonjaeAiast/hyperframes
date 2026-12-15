# AI 자동화 부업 사례 쇼츠 (2026-12-05)

HyperFrames 프로젝트 · 9:16 세로형 1080×1920 · 30초 · 30fps

## 구성

| 구간 | 내용 |
| --- | --- |
| 0.0–3.4s | 훅 · "AI에게 100달러 건넨 직장인, 월 2,036만 원" |
| 3.4–9.5s | 사례 1 · Robby Houston (Heyron) |
| 9.5–15.6s | 사례 2 · Hevin Kalathiya·Nishant (ScaleReach) |
| 15.6–21.7s | 사례 3 · Krystian Koronowski (CaptureFlow) |
| 21.7–26.4s | 오늘 바로 할 것 · 긴 영상 1개 → 쇼츠 10개 대행 |
| 26.4–30.0s | 결론 + 출처 |

## 근거 수치

| 사례 | 원문 표기 (검증일) | 원화 환산 (1,322.7원/$) |
| --- | --- | --- |
| Robby Houston · Heyron | 2026-12-04 TrustMRR: MRR $15,395 · 구독 530명 · 최근 30일 $15,224 · 누적 $326,444 · 월 $49 | 20,362,967원 (30일 20,136,785원) |
| Hevin Kalathiya · ScaleReach | 2026-12-04 TrustMRR: 최근 30일 $15,264 · MRR $6,265 · 구독 344명 · 누적 $17,607. 11-30 웹헌터 집계는 30일 $16,301 / MRR $6,885 / 383명 | 20,189,693원 (MRR 8,286,716원) |
| Krystian Koronowski · CaptureFlow | 2026-12-04 TrustMRR: MRR $4,917 · 최근 30일 $5,907 · 누적 $34,268 · 구독 8건 | 6,503,716원 (30일 7,813,189원) |

환율 기준: 2026-12-04 서울외환시장 주간거래 종가 1,322.7원/USD (뉴시스·서울경제 2026-12-04 보도).
금액은 모두 원문 표기이며 매출(revenue)이지 이익(profit)이 아닙니다. Heyron은 2026년 4월 $62,946 고점 뒤
8개월 연속 감소 중이라는 점을 화면에 함께 적었습니다.

## 출처

- Robby Houston, Heyron — TrustMRR 2026-12-04 18:11 갱신, Stripe 검증: https://trustmrr.com/startup/heyron (해설: https://theaireceipts.com/case-studies/heyron/)
- Hevin Kalathiya·Nishant, ScaleReach — TrustMRR 2026-12-04 18:07 갱신, Dodo Payments 검증: https://trustmrr.com/startup/scalereach (해설: https://webhunter.io/en/stories/scalereach)
- Krystian Koronowski, CaptureFlow — TrustMRR 2026-12-04 20:56 갱신, Stripe 검증: https://trustmrr.com/startup/captureflow (해설: https://www.proofofincomeai.com/case-captureflow)

## 실행

```bash
npx hyperframes preview    # 브라우저 미리보기
npx hyperframes render     # MP4 렌더
npx hyperframes check --json
```

폰트: Noto Sans KR(700/900)를 `assets/fonts/`에 포함했습니다. 숫자도 같은 폰트(900)로 그려
어느 환경에서나 레이아웃이 같게 나옵니다. GSAP은 공식 예시처럼 CDN에서 불러옵니다.

## 검증

헤드리스 Chromium(1080×1920)으로 2.0s·6.5s·12.5s·18.5s·24.0s·29.2s 프레임을 렌더해
텍스트가 캔버스와 768px 본문 컬럼을 벗어나지 않는지 확인했습니다(위반 0건).
장면 전환(9.8s)에서 이전 장면 opacity 0.00, 다음 장면 0.80으로 교차 확인.

## 영상 파일

`ai-sidehustle-2026-12-05.mp4` — 1080×1920 · 30초 · 30fps · H.264(crf18)/AAC 192k 스테레오 · 배경음악 포함 · 2.7MB
(같은 폴더에 함께 들어 있습니다)
