# market-data

주요 시장지표와 종목별 등락률을 자동으로 수집해 JSON 파일로 제공하는 저장소입니다.

## 수집 내용

| 파일 | 내용 | 갱신 주기 |
|---|---|---|
| `docs/market.json` | 코스피(^KS11), 코스닥(^KQ11), 원/달러 환율(KRW=X), 나스닥(^IXIC)의 현재가와 전일 대비 등락 | 5분마다 |
| `docs/stocks.json` | `stock_inform.csv`에 있는 종목별 현재가와 전일 대비 수익률 | 평일 장중(09:00~16:00 KST) 15분마다 |

## 동작 방식

- GitHub Actions가 `scripts/fetch-market.js`, `scripts/fetch-stocks.js`를 정해진 주기로 실행합니다.
- 두 스크립트 모두 외부 패키지 없이 Yahoo Finance 차트 API를 직접 호출합니다.
- 종목 수집은 요청 과부하(HTTP 429)를 막기 위해 동시 요청을 10개로 제한합니다.
- 값이 바뀐 경우에만 `github-actions[bot]`이 커밋합니다. 커밋 수가 많은 것은 이 자동 갱신 때문입니다.

학습용 프로젝트이며 투자 권유가 아닙니다.
