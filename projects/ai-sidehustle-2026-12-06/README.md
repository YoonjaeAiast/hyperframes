# 1인 AI 자동화 부업 사례 쇼츠 (2026-12-06)

HyperFrames 프로젝트 · 9:16 세로형 1080×1920 · 30초 · 30fps

## 구성

| 구간 | 내용 |
| --- | --- |
| 0.0–3.4s | 훅 · "혼자 일하는 세 사람이 월 3,134만 원" |
| 3.4–9.5s | 사례 1 · Pietro Del Franco (Agentibus) |
| 9.5–15.6s | 사례 2 · Adam (Blawgy) |
| 15.6–21.7s | 사례 3 · Ethan Nguyen (Vsub) |
| 21.7–26.4s | 오늘 바로 할 것 · 얼굴 없는 쇼츠 제작 구독 |
| 26.4–30.0s | 결론 + 출처 |

## 근거 수치

| 사례 | 원문 표기 (검증일) | 원화 환산 (1,321.0원/$) |
| --- | --- | --- |
| Pietro Del Franco · Agentibus | 2026-12-05 TrustMRR: MRR $5,815 · 활성 구독 8건 · 최근 30일 $2,505 · 누적 $69,268 · 1인 · 에스토니아 | 7,681,615원 (30일 3,309,105원, 누적 91,503,028원) |
| Adam · Blawgy | 2026-12-05 TrustMRR: MRR $5,880 · 구독 34건 · 최근 30일 $3,707 · 누적 $47,632 · Pro $69/월 · Pro+ $89/월 · 1인 · 미국 | 7,767,480원 (30일 4,896,947원, 누적 62,921,872원) |
| Ethan Nguyen · Vsub | 2026-12-05 TrustMRR: MRR $12,027 · 구독 157건 · 최근 30일 $29,023 · 누적 $292,902 · $99/$199/$499 분량제 · 1인 · 베트남 | 15,887,667원 (30일 38,339,383원, 누적 386,923,542원) |

환율 기준: 2026-12-04 매매기준율 1,321.0원/USD (한국수출입은행 고시, 12-03 1,326.10원 대비 5.10원 하락).
12-05는 토요일이라 새 고시가 없어 이 값이 최신입니다.
금액은 모두 원문 표기이며 매출(revenue)이지 이익(profit)이 아닙니다. 세 사례 MRR 합계 $23,722(약 3,134만 원)는
화면용으로 우리가 더한 값이며, 개별 수치는 각 출처의 원문 표기입니다.

화면에 함께 적은 단서:
- Blawgy는 창업자가 다른 제품에 집중하려고 매물로 등록한 상태입니다.
- Vsub는 결제 대행 Lemon Squeezy가 2027-03-31 종료를 예고하자 2026-11-26에 매물로 등록했습니다.
  페이팔 포함 총 MRR 약 $5만은 창업자 주장으로 미검증이라 화면에 넣지 않았습니다.

## 출처

- Pietro Del Franco, Agentibus — TrustMRR 2026-12-05 17:36 갱신, Stripe API 검증: https://trustmrr.com/startup/agentibus-o (해설: https://ai-founder-atlas.pages.dev/cases/agentibus/)
- Adam, Blawgy — TrustMRR 2026-12-05 21:35 갱신, Stripe API 검증: https://trustmrr.com/startup/blawgy-com (해설: https://theaireceipts.com/case-studies/blawgy/)
- Ethan Nguyen, Vsub — TrustMRR 2026-12-05 갱신, Lemon Squeezy API 검증: https://trustmrr.com/startup/vsub (해설: https://theaireceipts.com/case-studies/vsub/)
- 환율 — 한국수출입은행 2026-12-04 고시 1,321.00원: https://kospulse.com/%EC%8B%9C%EC%9E%A5/%EC%9B%90%EB%8B%AC%EB%9F%AC-%ED%99%98%EC%9C%A8/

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
텍스트가 캔버스와 768px 본문 컬럼을 벗어나지 않는지 확인했습니다(위반 0건, 장면별 최대 우측 764px·최대 하단 1226px).
폰트 로드 정상(`loaded`, 900 웨이트 확인), GSAP CDN 로드 정상, 페이지 오류 0건, 타임라인 30초·31트윈.
선언한 변수 6개가 모두 화면 텍스트에 바인딩되어 있습니다.
장면 전환(15.9s)에서 이전 장면 opacity 0.00, 다음 장면 0.80으로 교차 확인.
기록·프레임: `_check/` (`report.json`, 6장면 PNG, 전환 3장).

## 영상 파일

`ai-sidehustle-2026-12-06.mp4` — 1080×1920 · 30초 · 30fps · H.264(crf18)/AAC 192k 스테레오 · 배경음악 포함 · 2.6MB
(같은 폴더에 함께 들어 있습니다)
