# UPDATE_SPEC.md — Global Macro Intelligence Report 갱신 명세

`index.html`(Global Macro Intelligence Report)은 **스크립트로 생성되지 않는다.**
라이브 웹 리서치 → HTML 재작성 방식이며, 매일 Claude 예약작업이 이 명세대로 갱신·push한다.
(원래 `DANKIM82/industry-analyzer`의 `geopolitics.html`이었으며 2026-11-23 이 레포로 분리.)

라이브 URL: https://dankim82.github.io/global-macro-report/

---

## 0. 갱신 모드

매 실행 시 아래 순서로 모드를 판정한다.

**전면 개정 (Full)** — 다음 중 하나라도 해당하면:
- 직전판 `AS OF`가 7일 이상 지났다
- 블로터 트레이드 중 하나가 invalidation에 도달했다
- 지배적 리스크(우선순위 1)가 바뀔 만한 사건이 발생했다 (전쟁·정권교체·중앙은행 서프라이즈·시장 급변 등)
- 월요일(KST) 실행

전면 개정은 §3의 전 섹션을 다시 쓴다. 우선순위·확률·블로터 재평가 포함.

**일일 갱신 (Daily)** — 그 외. 논지와 블로터 구조는 유지하고 다음만 갱신한다:
- 헤더 `AS OF` 날짜·시각
- Prior Book Scorecard: 각 트레이드의 현재 레벨, invalidation까지 거리
- Cross-Asset Level Dashboard 레벨 (직전판 ref 열은 직전 **전면 개정판** 값 유지)
- Timeline and Impact Matrix: 직전 실행 이후 신규 사건 추가
- Hard Catalyst Calendar: 지난 일정 제거·신규 일정 추가
- Monitoring Triggers 중 발동된 항목에 `TRIGGERED YYYY-MM-DD` 표시
- Executive Summary 맨 위에 "오늘의 변화" 1~3줄 (변화 없으면 "의미 있는 변화 없음"이라고 쓴다)
- Live Verification Checklist 갱신
- 개정 이력에 한 줄 추가

변화가 없는 날에도 레벨과 날짜는 갱신한다. 내용을 지어내서 채우지 않는다.

## 1. 산출물 규격

- 단일 파일 `geopolitics.html`, **완전 self-contained**.
  CDN·외부 폰트·외부 스크립트·이미지 **금지**. 오프라인/인쇄 렌더링 대응.
- 언어: 한국어 본문 + 영문 섹션 헤더.
- CSS는 기존 파일의 `:root` 토큰·클래스 체계를 **그대로 승계**한다.
  (`.tag`, `.blotter`, `.card`, `.scn`, `.trig`, `.cross`, `.res`, `.pill` 등)
- 표는 반드시 `.tblwrap`(overflow-x:auto)로 감싼다 — 모바일에서 본문이 가로 스크롤되면 안 된다.
- 리터럴 `&`는 `&amp;`로 이스케이프.

## 2. 신뢰도 태깅 규칙 (절대 준수)

| 태그 | 의미 | 사용 조건 |
|---|---|---|
| `F` | 검증가능 사실 | **1차 출처 또는 복수 통신사로 확인된 것만.** 날짜를 함께 적는다 |
| `M` | 시장 해석/컨센서스 | 프라이싱·애널리스트 견해. "누가 그렇게 본다"를 명시 |
| `V` | 전략가 추론/가정 | 확률·variant view·사이징은 전부 여기 |
| `⚠ verify` | 단말 확인 필요 | 라이브 레벨 전부. **출처 간 값이 다르면 단일값 금지 → 밴드로 표기** |
| `post-cutoff` | 컷오프 이후 | 모델 지식 컷오프 이후 사건. 라이브 조회 기반임을 명시 |

**금지 사항**
- 모르는 수치를 그럴듯하게 채우지 않는다. "데이터 미확보, 라이브 확인 필요"로 남긴다.
- YTD와 y/y를 섞지 않는다. (06-26판이 KOSPI에서 이 실수를 했다.)
- 2차 출처(집계 사이트)만으로 `F`를 붙이지 않는다.

## 3. 필수 섹션 순서

0. **Errata** — 직전판에서 사실관계가 틀린 것이 있으면 **맨 위에** 명시. 없으면 생략.
1. **Prior Book Scorecard** — 직전판 트레이드별 entry ref / 현재 레벨 / PAID·LOSS / 사후 판단·다음 행동.
   *사후 평가 없는 리서치는 리서치가 아니다. 이 섹션은 생략 불가.*
2. **Trade Blotter** — conviction 내림차순. 각 행: Idea / Direction·Instrument / Conv(0-5) / Horizon /
   **Invalidation(반증조건)** / Sizing. 신규는 `NEW` 배지, 승계는 "← T# 승격/교정" 표기.
3. **Executive Summary (Manager's Note)** — 번호 목록 5~6개. 각 항목은 굵은 리드 문장으로 시작.
   마지막 항목은 항상 **북 구성**(상관·세타예산·합산 사이징 상한).
4. **Section Cards** — 우선순위별. 각 카드는 **7단계 고정**:
   `1 Temporal Evolution` / `2 Transmission` / `3 Current Pricing + Variant View` /
   `4 Scenarios` / `5 Trade Expression` / `6 Portfolio Fit` / `7 Monitoring Triggers` + 하단 `Cross-Asset Confirmation`.
   **우선순위는 매판 재평가한다.** 그 시점의 지배적 리스크가 1번이다 (08-27판은 미국 통화·재정을 신설해 1번에 놓았다).
5. **Scenario Probability Matrix** — 섹션 × Base/Bull/Bear(합 100%) + Tail(별도, 합산 제외).
   직전판 대비 확률이 바뀐 행은 표 하단에 이유를 적는다.
6. **Cross-Asset Level Dashboard** — 자산 / 현재 레벨 / 직전판 ref / 비고·신뢰도.
7. **Timeline and Impact Matrix** — 직전판 이후 신규 사건만. 사건 / 시기 / 시장 반응 / 현재 영향도 / 신뢰도.
8. **Hard Catalyst Calendar** — 날짜 / 이벤트 / 연결 트레이드 / 왜 중요한가.
   **모든 옵션 만기는 이 표의 관련 날짜 이후로 설정한다.**
9. **Live Verification Checklist** — `RATES / FX / CMDTY / EQUITY / VOL / EVENT / POSITIONING / FUND` 카테고리.
   본문의 모든 `⚠ verify`가 여기 집계되어야 한다.
10. **Disclaimer + 개정 이력.**

## 4. 하우스 스타일 (트레이드 표현)

- 절대방향(outright)보다 **상대가치(RV)·비대칭 옵션(convexity)** 우선.
- 북 전체는 **long-vol, low-gross, delta≈flat**.
- 모든 아이디어에 **명시적 invalidation**이 있어야 한다. 없으면 아이디어가 아니다.
- 크라우디드 트레이드는 **0.5x 상한**. (이 규율이 06-26판 T6의 손실을 절반으로 막았다.)
- 상관된 컨벡시티(risk-off·USD 축 등)는 **합산 프리미엄 상한**을 명시.
- 세타 예산을 bps로 명시하고, 캐리·RV로 어떻게 상쇄하는지 적는다.

## 5. 리서치 절차

1. 직전판의 `AS OF` 날짜를 확인하고, **그날 이후 오늘까지**를 조사 구간으로 잡는다.
2. 섹션별로 병렬 조사한다. 최소 축: **미국 통화·재정 / 중동·에너지 / 미중 / 동북아 / 유럽**
   + **크로스에셋 레벨**(금리·FX·원자재·주식·변동성) 별도 1건.
3. 각 조사는 **(a) 날짜·출처 있는 사실 (b) 타임스탬프 있는 레벨 (c) 컨센서스 해석 (d) 확인 실패 항목**으로
   분리해서 받는다. (d)를 빠뜨리면 안 된다 — 그게 체크리스트가 된다.
4. **직전판의 전제를 능동적으로 반증 시도한다.** 06-26판의 "8월 관세 절벽"은 애초에 존재하지 않았고,
   이는 리서치가 아니라 캘린더 검증을 안 해서 생긴 오류였다.
5. 중앙은행·정부·통계청 **1차 자료**를 우선한다 (federalreserve.gov, boj.or.jp, ecb.europa.eu,
   bls.gov, bea.gov, treasury.gov, eurostat, federalregister.gov, IR 공시).
6. 출처 간 값이 충돌하면 **양쪽을 다 적고 밴드로 표기 + 체크리스트 등재.** 임의 선택 금지.

## 6. 배포 (이 레포)

```bash
python3 scripts/archive.py          # 현재 index.html을 archive/<AS OF 날짜>.html로 보관 + archive/index.html 재생성
# 새 index.html 작성
python3 scripts/check.py            # 외부 의존성·필수 섹션·AS OF 날짜 검증. 실패 시 push 금지
git add -A
git commit -m "report: daily|full update AS OF YYYY-MM-DD"
git push origin main
```

GitHub Pages(main 브랜치 루트)로 ~1분 내 반영.
같은 날 두 번 돌면 아카이브는 덮어쓴다.

## 7. 개정 이력

| 판 | 헤드라인 변화 |
|---|---|
| 2026-06-26 | 초판. 4섹션(미중·동북아·중동·유럽), T1~T8 |
| 2026-08-27 | 전면 개정. Prior Book Scorecard·Errata·Cross-Asset Dashboard·Hard Catalyst Calendar 신설. 우선순위 1에 **미국 통화·재정(초장기 텀프리미엄)** 추가 → 5섹션. 블로터 N1~N8로 재구성 |
| 2026-11-23 | industry-analyzer에서 분리, 일일 갱신 체계 도입. (08-27판은 원 레포에 push되지 않아 06-26판에서 출발) |
| 2026-11-23 (full) | 전면 개정(150일 경과·월요일). Errata 6건(미중 2025/2026 혼동, Strait Thunder, HSI/HSCEI 등). Scorecard: T1·T3 PAID, T2·T4·T5·T6·T7 LOSS. 우선순위 1 미국 통화·재정(Fed 인상 × AI 주식 급락) 신설, 미중 1→5. 블로터 N1~N8 |
| 2026-11-24 (daily) | 일일 갱신. NVIDIA Huang 복귀 → S&P +4.73%·VIX 27.1, 앞단 매파 유지(2y 4.66-4.70%·DXY 104.3). Brent $89.37. Errata 2건(NVIDIA 경위·KOSPI 종가). Scorecard에 N1~N8 일일 추적표 추가. 반증 도달 0건, 확인 실패 26건 |
| 2026-11-25 (daily) | 일일 갱신. 美 AI 칩 되돌림(NVDA 약 -7.4%, Nasdaq -1.48%)·11월 소비자신뢰 103.3 → 2y ~4.685%, Jan 추가 인상 69%. 아시아 지연 급반등(KOSPI +6.32% 5,006·SK하이닉스 +6.73%·TAIEX +8.99%) → N5 시차 손실 해소. Brent $91.40(+2.3%). Errata 2건(NVDA 11/23 종가·트럼프 발언 해석). 반증 도달 0건, 확인 실패 26건 |
| 2026-11-26 (daily) | 일일 갱신. USTR Section 301 과잉생산 관세 제안(中 20% 등 14개국, 빨라야 2027-01) → N7 테제 강화, 11/30 전면 개정에서 미중 우선순위 재평가 예정. 10월 core PCE 3.3%(예상 3.2%)에도 2y 4.637%(-4.6bp)·10y 4.846%(-8.4bp) → N1 유리·N6 불리. 아시아 칩 재급락(KOSPI -6.16% 4,697.51·SK하이닉스 -11.05%·TAIEX -4.80%), BNP Micron 하향. Brent $94.61(+3.5%). Errata 3건(NVDA 11/24 종가·SOX·NVIDIA 의회 일정). 반증 도달 0건, 확인 실패 27건. TradingView 한도 소진으로 FX 종가 다수 미확보 |
| 2026-11-27 (daily) | 일일 갱신(美 추수감사절 휴장 → 美 레벨 11/25 승계). BOK 3.25% 인상(5-2, 2027 성장률 2.9→4.1%). 아시아 소폭 반등(KOSPI +0.29% 4,711.21·SK하이닉스 +2.23%·TAIEX +2.50%), STOXX 600 +1.8%. 쿠웨이트 드론 공격(이탈리아인 2명 사망, 이란 부인)·IRGC 기뢰 주장·Houthi Ras Tanura 주장 → Brent Jan 장중 $95.6-96.25(정산 미확보), N3 트리거 근접. 中 MOFCOM "권리 유보"만, 보복 없음. Errata 3건(USTR 의견 1/5·공청회 1/25, 도쿄 CPI 11/27, OAT-Bund 11/24-25 보완). 반증 도달 0건, 확인 실패 27건 |
| 2026-11-29 (daily) | 일일 갱신(11/28 실행분 없음, 2일 구간). 美 단축장 칩 반등(S&P +1.60% 주간 +5.6%·SOX +4.69%·VIX 23.81)·금리 반등(2y 4.69-4.71%·10y 4.94%) → N1 반증선 ~30bp로 축소, N5 숏레그(SMH +4.2%) 불리로 RV 약 -10%p. KOSPI +4.34% 4,915.68·증시안정펀드 확대 검토. 도쿄 core CPI 2.9%(예상 3.0%)·core-core 2.5%. 獨 2027 예산 통과. 美 CENTCOM 봉쇄 돌파 선박 무력화·Houthi Jazan 정유소 차질(N3 트리거 부분 충족, 미발동). Brent Jan $95.44·Feb $90.84. Errata 3건(Brent 11/26 정산 $96.57·쿠웨이트 공격 표기·도쿄 CPI). TradingView 복구로 5y·SOX·SMH 확보(단일 피드). 반증 도달 0건, 확인 실패 26건 |
| 2026-11-30 (full) | 전면 개정(월요일). Errata 3건(N5 반증 1/2 충족 누락: 10월 반도체 수출 MoM -6.4% · 미중 휴전 11/9 2차 연장 경위 · NVIDIA 12/1 하원 면담과 12/3 상원 청문회는 별개). 1주 채점 PAID 0·FLAT 3·LOSS 4·재기준 1. 우선순위 동북아 4→3·유럽 3→4. 확률 미국 50/22/28·중동 48/25/27·유럽 55/20/25. N3 풋레그 Jun27→Aug27(OPEC+ 2027 쿼터 6/6 연기), N5 0.5x→0.25x(12/1 수출 <$56.4bn이면 반증), N6 entry 58bp 재기준, N1·N2·N7 conv 하향. 佛 상원 세입편 채택(적자 -5.1%)·UKMTO severe. 반증 도달 0건, 확인 실패 25건 |
| 2026-12-01 (daily) | 일일 갱신(11/30 세션). KOSPI +6.21% 5,221.17·SK하이닉스 +11.44%(자사주 일일 매입 2배·당국 시장안정 조치, BigGo 단일) → N5 RV 손실 -10%p → -1.2%p, 반증 판정(11월 반도체 수출 &lt;$56.4bn)은 12/1 09:00 KST 발표로 이번 실행 이후. 美 2y 4.76-4.78%(+5~7bp, Chicago PMI 57.4) → N1 반증선 ~22-24bp, 2y 4.85% 선제 1/3 축소 규칙 신설. OAT-Bund 137.0bp(TradingView 단일, OAT -9.5bp) → N2 130bp 규칙 근접. UKMTO 11/27-28 유조선 2척·예인선 피격 확인·IRGC 기뢰 3척 주장·CENTCOM 기뢰부설 무인정 타격, Brent Feb $90.44 무반응. 中 11월 PMI 49.4. 10y 방향 충돌(4.92 vs 4.96%). Errata 없음. 반증 도달 0건, 확인 실패 27건 |
| 2026-12-02 (daily) | 일일 갱신(12/1 세션). 한국 11월 수출 $121.6bn·반도체 $62.98bn(+264.9%, MoM 약 +11.7%) → N5 반증 미도달·카운트 리셋, "&gt;$60bn 복원" 트리거 발동(0.25x → 0.375x). 美 ISM 55.4·JOLTS 7.7M·유가 → 2y 4.851%·10y 5.068%(5% 재돌파) → N1 2y 4.85% 선제 축소 규칙 발동(1/3, 경계값·단일 피드 → par 확인 후 집행), N6 5s30s 51.3bp(45bp 절반 축소 규칙 신설). IRGC 유조선 3척 기뢰 피격 주장·Ghalibaf 위협 → Brent Feb $94.79(+4.8%) 원월물 첫 반응. USD/JPY 160.85(N4 반증선까지 ~2.6%). VIX 19.26. Errata 없음. 반증 도달 0건, 확인 실패 28건 |
| 2026-12-03 (daily) | 일일 갱신(12/2 세션). OAT 10y 4.577%(−13.75bp, TradingView)·OAT-Bund 126.0bp vs Trading Economics "약 4.7%" → 밴드 126-138bp, N2 130bp 절반 익절 규칙 조건부 발동(단말 확인 후 집행)·반증 120bp까지 ~6-18bp(佛 내각 49.3 논의, 유로존 11월 HICP 3.7%). Huang 하원 비공개 증언 후 NVDA −3.2%·SOX −2.6% vs SK하이닉스 +2.5% → N5 RV +2.2%p 첫 플러스. ADP 76k, 2y 4.85-4.86%(2개 출처) → N1 1/3 축소 확정. USD/JPY 장중 161.47·가타야마 경고. IRGC 누계 5척 기뢰 주장(미확인), Brent Feb $95.3-95.8. TAIEX·Brent 12/1 정산 해소. Errata 없음. 반증 도달 0건, 확인 실패 29건 |
| 2026-12-04 (daily) | 일일 갱신(12/3 세션). ISM 서비스 55.8(컨센 54.5)·실업수당 181k(1969년 이후 최저, 단일) → 2y 4.879%·5s30s 48.5bp, N1 반증선 ~12bp·N6 45bp 절반 축소 규칙까지 ~3.5bp. Huang 상원 은행위 청문회(밀수 인정·준법 조치·Lutnick 12/17 소환 압박), 입법·BIS 조치 없음 → NVDA −0.8%, SOX +3.9%(MU GS 상향)·KOSPI +3.17% 5,518·SK하이닉스 ₩1,337,000 → N5 RV +2.0~2.8%p(TE 등락률 충돌). OAT-Bund 131.7bp로 130bp 위 복귀 → N2 신규 집행 없음(12/2 TV vs TE 충돌 미해소). Brent Feb $92.9(−2.5%, EIA +3.3M)·Aug27 $82.26(풋 80까지 ~$2.3). BTC −9%(NSA 양자내성 암호 권고). Errata 없음. 반증 도달 0건, 확인 실패 30건 |
| 2026-12-05 (daily) | 일일 갱신(12/4 세션). 美 11월 NFP −6k(컨센 80-92k)·9-10월 −78k·실업률 4.0%·AHE +3.0% y/y → 2y 4.80%(−8bp)·5s30s 51.7bp 불스티프, 12/9 +25bp 91.5-94.6% 유지 → N1 반증선 ~20bp·N6 45bp 규칙 후퇴. WSJ "OpenAI 매출 ~$50bn 정체" → KOSPI −5.01% 5,241.55(장중 +3%에서 반전·사이드카)·SK하이닉스 −6.3%·NVDA −7.8%(10-Q 기한 경과·지연 보도)·SOX −6.4%·VIX 21.66 → N5 양 레그 동반 하락, RV +2.1~2.4%p 불변. OAT-Bund 130.05bp(N2 130bp 규칙 경계, 단말 확인 조건부). Brent Feb $91.3-91.6·Aug27 $80.82 → N3 풋레그 이익 보호 규칙 신설(Aug27 &lt;$80 2일 → 1/3 익절). BTC $48.1k. 시장 급변이나 우선순위 1 논지를 확인하는 사건 → 일일 유지, 재평가는 12/7 전면 개정. Errata 없음. 반증 도달 0건, 확인 실패 31건 |
| 2026-12-06 (daily) | 일일 갱신(일요일·주말, 거래 세션 없음 → 레벨 12/4 종가 승계, BTC만 $43.7k). NVIDIA 12/4 NT 10-Q(내부통제 중대한 취약점·과거 ICFR/PwC 의견 신뢰 철회·대만 통제품목 출하 재평가·Huang 관련 이사회 독립조사, 제출 시한 12/9 출처 충돌, EDGAR 원문 미조회) → N5 숏레그·N7 재료. 12/4 美 F-16 오만 앞바다 추락(원인 공방, 12-05판 누락분)·이란 "유조선 5척 폭발" 주장·사우디 Houthi 항만 공격 비난 vs Guterres "Hormuz 재개 ↔ 민수 농축" 교환안(Doha Forum) → N3 양방향 재료, 트리거 미발동. 확률·블로터 불변, 재평가는 12/7 전면 개정. Errata 없음(보완 3건: BTC 12/4 종가·NT 10-Q 구체화·F-16 누락). 반증 도달 0건, 확인 실패 33건 |
| 2026-12-07 (full) | 전면 개정(월요일, 주말 → 레벨 12/4 종가 승계·BTC $46.6k·TAIEX 40,963.46 신규). Errata 4건(12/3 리야드 도심 피격 누락·NVIDIA 10-Q 기한 12/9 정정·IRGC 유조선 5-6척 밴드·F-16 11/21 vs 12/4 구분). 1주 채점 PAID 2·FLAT 2·LOSS 4, 손실 3건(N1·N4·N6) Fed 앞단 공통 원인 → Fed 축 합산 손실 한도 NAV 0.6% 신설. 우선순위 불변. 확률 미국 45/25/30·중동 48/22/30·동북아 50/17/33·유럽 55/23/22·미중 58/14/28. N4 conv 3.5→3, N2 3→2.5, N5 반증에 Micron 12/17 추가. 주말: IRGC 유조선 주장·리야드 재피격·CIA "이란 원유 12월 말 소진"·트럼프 "이스라엘 새 정부 후 재공습 타당"·CR 이란 예산 분쟁. N1 SEP 트리거(2027 2회+)가 컨센 수준. 반증 도달 0건, 확인 실패 30건 |
| 2026-12-08 (daily) | 일일 갱신(12/7 세션). NVIDIA 10-Q 지연·대만 통제품목 출하 재검토의 첫 아시아 거래 → TAIEX −5.07% 38,886.28(TSMC −5.3%)·NVDA −5.7% $130.87·SOX −4.0%·MU −6.7% vs KOSPI −0.34% 5,223.94·SK하이닉스 −1.5% → N5 RV +2.2 → +5.1%p(RV +6%p 1/3 익절 규칙 신설). OAT 단독 −7.2bp → OAT-Bund 125.0bp → N2 130bp 규칙 발동(1/3 → 1/6), 반증 120bp까지 ~5bp, 佛 PLFSS 49.3 12/8·불신임 12/11 예상(LCP). 걸프: IRGC 기뢰 피격 주장 2-4척·Houthi 드론 리야드 Al Faisaliah 타격(부상 없음)·CENTCOM Fogas 무력화·이란 "최고지도자 핵협상 불허" vs Brent Feb $89.9-90.7(−1~2%)·Aug27 $80.78. CBS NVIDIA–Mellanox 中 비밀 합의 vs AG "위법 증거 없음". 2y 4.79-4.81% 보합, VIX 23.25. Errata 없음(보완 3건: 리야드 Houthi 드론·F-16 CENTCOM 예비 평가·10-Q 기한 출처 충돌). 반증 도달 0건, 확인 실패 30건 |
| 2026-12-09 (daily) | 일일 갱신(12/8 세션). KOSPI +2.0% 5,328.41·SK하이닉스 +2.9% ₩1,270,000 vs SMH −0.1% → N5 RV +8.4%p, 사전 규칙(RV +6%p)대로 1/3 익절 0.375x → 0.25x, 잔여 RV +3%p 하회 시 절반 축소 규칙 신설. DOJ $2.5bn NVIDIA 서버 우회 사건 수정 기소(Megaspeed 대리 中 CEO Shao, NVIDIA 피고 아님)·NVIDIA 이사회 10-Q 추가 지연 검토 보도 → NVDA −0.8%·SMCI −3.2%, S&P +0.48%(MSFT +4%)·VIX 21.84. NVIDIA NT 10-Q EDGAR 원문 첫 조회(대만 통제품목 출하 재평가 → F). 佛 Lecornu PLFSS 1부 첫 49.3 → PS·LFI 불신임 표결 12/11, RN 기권 신호 → OAT-Bund 127.7bp(Bund 강세 몫), N2 1/6 유지. FOMC 1일차 2y 4.828%(+3bp)·5s30s 52.1bp. Brent Feb $90.75(+1%)·Aug27 $81.22, IRGC 12/7 유조선 3척 기뢰 주장·UKMTO LNG선 Khasab 피격 vs 아람코 OSP 인하·OPEC+ 동결. 中 11월 수출 +30.2%(집계). 보완 3건(12/4-5 푸자이라·디바 피격 누락·12/7 LNG선·NT 10-Q 원문). 반증 도달 0건, 확인 실패 29건 |
| 2026-12-10 (daily) | 일일 갱신(12/9 세션 + FOMC). Fed +25bp 4.00-4.25%(12-0)·SEP 2027 중앙값 4.6%(2회 추가, 3회 8명)·장기 3.4% = 컨센 일치(서프라이즈 아님) → N1 "SEP 2회+ 단독 → 절반 축소" 규칙 발동(2/3 → 1/3), 반증 2조건 중 1 충족·core CPI(12/10 22:30 KST) 대기. 2y 4.798%(−3bp)·5s30s 52.6bp·VIX 20.73·MOVE 88.7. SK하이닉스 −3.23% ₩1,229,000(외인 4일 연속 순매도 ~₩3.5tn) vs Micron +11.1%(CHIPS 연계 자사주 제한 만료)·SMH +3.0% → N5 RV +1.5%p, "+3%p 하회 → 잔여 절반" 규칙 발동(0.25x → 0.125x). Houthi 리야드 Kingdom Tower 피격 13명 부상(1주 내 3번째, 사망 트리거 미발동)·Bessent 제재 강화 vs API +2.23mb → Brent Feb $89.70-90.35(출처 충돌)·Aug27 $81.21. NVIDIA 10-Q 제출(CNBC·EDGAR 색인, 본문 조회 실패). OAT-Bund 130.4bp. 보완 3건(Kyodo BOJ 1.5% 정부 통보 12/6·Khamis Mushait 12/8·10-Q 제출). 반증 도달 0건(근접 1: N1), 확인 실패 30건 |
| 2026-12-11 (daily) | 일일 갱신(12/10 세션). 美 11월 CPI 헤드 −0.1%·core +0.2% m/m(core y/y 2.9%, 컨센 부합) → N1 반증 ②(SEP 2회+ AND core ≥0.4%) 미완성·근접 해소, 사전 규칙대로 잔여 1/3 유지·1/27 FOMC 이월. NVIDIA 10-Q 위험요인(네오클라우드 자본조달·부지·전력 지연, 보증 최대 $3.5bn, 대만 고객 출하 벌금 "중대할 수 있음")·Nscale WV 공사 중단 → S&amp;P −2.91% 7,046.57·Dow −1,587pt·Nasdaq −3.03%·NVDA −5.5%·SOX −4.7%·VIX 26.2·DXY 105.69(21개월 최고)·금 −2.4~−3.9%·BTC $47.3k. 시장 급변이나 우선순위 1 논지 확인 사건(12-05 선례) → 일일 유지, 재평가 12/14. KOSPI +1.71% 5,351·SK하이닉스 +3.17%(美 급락 전 마감) → N5 RV +10.6%p 시차 왜곡, 0.125x 유지. 2y 4.759%·5s30s 52.5bp·OAT-Bund 132.0bp(佛 연금 물가연동 양보, 불신임 12/11)·Brent Feb $89.8-90.2·Aug27 $81.78·USD/JPY 161.66. Trump "Pickaxe Mount" 발언·사망 보고 없음. 하원 CR 3/19 통과·상원 미표결. Errata 정정 1건(12/7 LNG선 = 카타르 Umm Slal)·보완 3건. 반증 도달 0건, 확인 실패 31건 |
