# AI에게 일을 맡긴 1인 회사 3건 (2026-12-07)

HyperFrames 프로젝트 · 9:16 세로형 1080×1920 · 30초 · 30fps

## 구성

| 구간 | 내용 |
| --- | --- |
| 0.0–3.4s | 훅 · "혼자서 AI에게 일을 맡기면 월 780만 원부터" |
| 3.4–9.5s | 사례 1 · Gomotion AI (Iker, 스페인) |
| 9.5–15.6s | 사례 2 · Pushouse (Murat Erdogan, UAE) |
| 15.6–21.7s | 사례 3 · Enquiry Genie (George, 영국) |
| 21.7–26.4s | 오늘 바로 할 것 · 한 업종 문의 답장 자동화 |
| 26.4–30.0s | 결론 + 출처 |

## 근거 수치

| 사례 | 원문 표기 (검증일) | 원화 환산 (1,321.0원/$) |
| --- | --- | --- |
| Gomotion AI · Iker (스페인, 2026-07 창업) | 2026-12-06 TrustMRR: MRR $62,809 · 구독 1,311 · 최근 30일 $82,706 · 누적 $255,637 · 부트스트랩 | 82,970,689원 (30일 109,254,626원, 누적 337,796,477원) |
| Pushouse · Murat Erdogan (UAE, 2026-01 창업) | 2026-12-06 TrustMRR: MRR $27,244 · 구독 277 · 최근 30일 $44,672 · 누적 $369,785 | 35,989,324원 (30일 59,011,712원, 누적 488,486,385원) |
| Enquiry Genie · George (영국, 2025-04 창업) | 2026-12-06 TrustMRR: 최근 30일 $5,907 · 누적 $362,716 · £29/월(숙소 5곳) · 사용자 약 54명 | 7,803,147원 (누적 479,147,836원) |

환율 기준: 2026-12-04 매매기준율 1,321.00원/USD (한국수출입은행 고시).
12-05·06은 주말이라 새 고시가 없고, 12-07 고시는 08시 전에 발표되지 않아 이 값이 최신입니다.
금액은 모두 원문 표기이며 매출(revenue)이지 이익(profit)이 아닙니다.

화면에 함께 적은 단서:
- Gomotion AI는 최근 한 달 MRR이 15% 줄었습니다(11-14 $75,900 → 12-06 $62,809).
  이용약관상 자료화면의 저작권 정리는 사용자 몫이고, 유튜브의 대량생산 콘텐츠 수익 제한 규정과 부딪칠 수 있습니다.
- Pushouse는 TrustMRR 리스트에 팀 규모 표기가 없어 1인이라고 단정하지 않았습니다.
- Enquiry Genie는 리스트의 MRR 칸이 "활성 구독 없음"으로 표시돼(연간 결제 등으로 보임)
  월 반복매출 대신 최근 30일 매출만 화면에 넣었습니다. 11월 2일 $3,376 → 12월 6일 $5,907.

## 출처

- Iker, Gomotion AI — TrustMRR 2026-12-06 17:42 갱신, Stripe API 검증: https://trustmrr.com/startup/iker
  해설: https://theaireceipts.com/case-studies/gomotion-ai/
- Murat Erdogan, Pushouse — TrustMRR 2026-12-06 22:12 갱신, Stripe API 검증: https://trustmrr.com/startup/pushouse
  사례 정리: https://aisidehustles.lumexforge.com/case/pushouse-whatsapp-ai-automation-ecommerce
- George, Enquiry Genie — TrustMRR 2026-12-06 20:52 갱신, Stripe API 검증: https://trustmrr.com/startup/enquiry-genie
  사례 정리: https://aisidehustles.lumexforge.com/case/enquiry-genie-ai-replies-for-airbnb-hosts
- 환율 — 한국수출입은행 2026-12-04 고시 1,321.00원: https://kospulse.com/%EC%8B%9C%EC%9E%A5/%EC%9B%90%EB%8B%AC%EB%9F%AC-%ED%99%98%EC%9C%A8/

## 실행

```bash
npx hyperframes preview    # 브라우저 미리보기
npx hyperframes render     # MP4 렌더
npx hyperframes check --json
```

폰트: Noto Sans KR(700/900)를 `assets/fonts/`에 포함했습니다. GSAP은 공식 예시처럼 CDN에서 불러옵니다.

## 검증

헤드리스 Chromium(1080×1920)으로 2.0s·6.5s·12.5s·18.5s·24.0s·29.2s 프레임을 렌더해
텍스트가 캔버스와 768px 본문 컬럼을 벗어나지 않는지 확인했습니다(위반 0건, 장면별 최대 우측 826px·최대 하단 1226px, 기준 960/1248).
폰트 로드 정상(`loaded`, 900 웨이트 확인), GSAP CDN 로드 정상, 페이지 오류 0건, 타임라인 30초·31트윈.
선언한 변수 6개가 모두 화면 텍스트에 바인딩되어 있습니다.
기록·프레임: `_check/` (`report.json`, 장면 6장, 전환 3장).

## 영상 파일

`ai-sidehustle-2026-12-07.mp4` — 1080×1920 · 30초 · 30fps · H.264(crf18)/AAC 192k 스테레오 · 배경음악 포함 · 2.7MB
(같은 폴더에 함께 들어 있습니다)
