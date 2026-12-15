# AI 자동화 부업 사례 쇼츠 (2026-12-04)

HyperFrames 프로젝트 · 9:16 세로형 1080×1920 · 30초 · 30fps

## 구성

| 구간 | 내용 |
| --- | --- |
| 0.0–3.2s | 훅 · "AI 하나로 월 5,945만 원" |
| 3.2–9.4s | 사례 1 · Filip Panoski (Bazzly) |
| 9.4–15.6s | 사례 2 · Ernesto Lopez (VolumeReel) |
| 15.6–21.8s | 사례 3 · Yihui (Skillry) |
| 21.8–26.6s | 오늘 바로 할 것 · AI 리액션 클립 평생권 |
| 26.6–30.0s | 결론 + 출처 |

## 근거 수치

| 사례 | 원문 표기 | 원화 환산 (1,321.3원/$) |
| --- | --- | --- |
| Filip Panoski · Bazzly | 2026-11-25 기준 MRR $45,000 (1주 전 $42,000) / 요금제 $199·월 / 사용자 2,697명 | 59,458,500원 |
| Ernesto Lopez · VolumeReel | 출시 7시간 $10,446 / 12-02 누적 $14,208 / $49 평생권 1,300클립 | 13,802,300원 / 18,773,030원 |
| Yihui · Skillry | 2026-11-30 Stripe 검증 MRR $6,332 (11-19 $6,085, 구독 475명) / 최근 30일 $11,828 | 8,365,072원 |

환율 기준: 2026-12-03 서울외환시장 주간거래 종가 1,321.3원/USD (연합뉴스·뉴시스 2026-12-03 보도).
금액은 모두 원문 표기이며 매출(revenue)이지 이익(profit)이 아닙니다.

## 출처

- Filip Panoski, "A founder closed signups to his Reddit marketing tool. Monthly revenue still shot up to $45K.", Indie Hackers, 2026-11-25 — https://www.indiehackers.com/post/numbers/a-founder-closed-signups-to-his-reddit-marketing-tool-monthly-revenue-still-shot-up-to-45k-I0lcl0Tp31PyO93GyJgD
- Ernesto Lopez, "A founder is third on Marc Lou's hackathon board a day after his launch", Indie Hackers, 2026-12-02 — https://www.indiehackers.com/post/numbers/a-founder-is-third-on-marc-lous-hackathon-board-a-day-after-his-launch-c52mxziwQqKWRmVPgTlt
- Yihui, "Skillry sells packs for coding agents", ProofOfIncome, 2026-11-30 갱신 — https://www.proofofincomeai.com/case-skillry (검증 원장: https://trustmrr.com/startup/skillry)

## 실행

```bash
npx hyperframes preview    # 브라우저 미리보기
npx hyperframes render     # MP4 렌더
npx hyperframes check --json
```

폰트: Noto Sans KR(700/900)를 `assets/fonts/`에 포함했습니다. 숫자도 같은 폰트(900)로 그려
어느 환경에서나 레이아웃이 같게 나옵니다. GSAP은 공식 예시처럼 CDN에서 불러옵니다.

## 검증

헤드리스 Chromium(1080×1920)으로 2.0s·7.0s·13.0s·19.0s·24.5s·29.2s 프레임을 렌더해
텍스트가 캔버스와 768px 본문 컬럼을 벗어나지 않는지 확인했습니다(위반 0건).
장면 전환(3.45s)에서 이전 장면 opacity 0.00, 다음 장면 0.66으로 교차 확인.

## 영상 파일

`ai-sidehustle-2026-12-04.mp4` — 1080×1920 · 30초 · 30fps · H.264(crf18)/AAC 192k 스테레오 · 배경음악 포함 · 2.7MB
(같은 폴더에 함께 들어 있습니다)
