# 광고비 0원으로 월 1,324만 원 (2026-12-08)

HyperFrames 프로젝트 · 9:16 세로형 1080×1920 · 30초 · 30fps

## 구성

| 구간 | 내용 |
| --- | --- |
| 0.0–3.4s | 훅 · "혼자서 광고비 0원으로 월 1,324만 원" |
| 3.4–9.5s | 사례 1 · Facecam AI (Saketh Kotamraju, 미국) |
| 9.5–15.6s | 사례 2 · Hooked (Yaye, 미국) |
| 15.6–21.7s | 사례 3 · Flowshorts (Sathish Kumar, 인도) |
| 21.7–26.4s | 오늘 바로 할 것 · 이미 만드는 쇼츠를 대행으로 판다 |
| 26.4–30.0s | 결론 + 출처 |

## 근거 수치

| 사례 | 원문 표기 (검증일) | 원화 환산 (1,317.30원/$) |
| --- | --- | --- |
| Facecam AI · Saketh Kotamraju (미국, 2024-09 창업) | 2026-12-07 TrustMRR: 최근 30일 $10,053 · MRR $5,864 · 구독 434 · 누적 $18,296 · 1인·부트스트랩 | 13,242,817원 (MRR 7,724,647원) |
| Hooked · Yaye (미국, 2025-01 창업) | 2026-12-07 TrustMRR: 최근 30일 $7,602 · 누적 $28,545 · MRR $1,268(32구독) · 사용자 약 27,000명 | 10,014,115원 (누적 37,602,328원) |
| Flowshorts · Sathish Kumar (인도, 2026-02 창업) | 2026-12-07 TrustMRR: 최근 30일 $2,040 · MRR $1,957 · 구독 52 · 누적 $28,188 · 1인·부트스트랩 | 2,687,292원 (MRR 2,577,956원) |

환율 기준: 2026-12-07 매매기준율 1,317.30원/USD (한국수출입은행 고시).
12-08 고시는 아침 8시 전에 발표되지 않아 이 값이 최신입니다.
금액은 모두 원문 표기이며 매출(revenue)이지 이익(profit)이 아닙니다.

화면에 함께 적은 단서:
- Facecam AI는 실시간 얼굴·목소리 변환 도구라 초상권·사칭 리스크가 있어 그대로 따라 하기는 권하지 않습니다. 매각 등록($99k, 2.7x) 상태입니다.
- Hooked는 구독이 아니라 $49~$99 일회성 결제가 매출의 대부분입니다(MRR은 전체의 약 17%).
- Flowshorts는 매각 의사가 표명된 매물입니다($20k, 0.8x). 매출 자체는 Dodo Payments API로 검증된 값입니다.

## 출처

- Facecam AI · Saketh Kotamraju — TrustMRR 2026-12-07 18:56 갱신, Stripe 검증: https://trustmrr.com/startup/facecam-ai
- Hooked · Yaye — TrustMRR 2026-12-07 16:54 갱신, Stripe 검증: https://trustmrr.com/startup/hooked
- Flowshorts · Sathish Kumar — TrustMRR 2026-12-07 18:56 갱신, Dodo Payments 검증: https://trustmrr.com/startup/flowshorts
- 환율 — 한국수출입은행 2026-12-07 고시 1,317.30원: https://kospulse.com/%EC%8B%9C%EC%9E%A5/%EC%9B%90%EB%8B%AC%EB%9F%AC-%ED%99%98%EC%9C%A8/

## 실행

```bash
npx hyperframes preview    # 브라우저 미리보기
npx hyperframes render     # MP4 렌더
npx hyperframes check --json
```

폰트: Noto Sans KR(700/900)를 `assets/fonts/`에 포함했습니다. GSAP은 공식 예시처럼 CDN에서 불러옵니다.

## 검증

헤드리스 Chromium(1080×1920)으로 2.0s·6.5s·12.5s·18.5s·24.0s·29.2s 프레임을 렌더해
텍스트가 캔버스와 768px 본문 컬럼을 벗어나지 않는지 확인했습니다(위반 0건, 장면별 최대 우측 841px·최대 하단 1226px, 기준 960/1248).
폰트 로드 정상(`loaded`, 900 웨이트 확인), GSAP CDN 로드 정상, 페이지 오류 0건, 타임라인 30초·31트윈.
선언한 변수 6개가 모두 화면 텍스트에 바인딩되어 있습니다.
기록·프레임: `_check/` (`report.json`, 장면 6장, 전환 3장).

## 영상 파일

`ai-sidehustle-2026-12-08.mp4` — 1080×1920 · 30초 · 30fps · H.264(crf18)/AAC 192k 스테레오 · 배경음악 포함 · 2.7MB
(같은 폴더에 함께 들어 있습니다)
