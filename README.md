# lotto-data

한국 로또 6/45 당첨 데이터셋입니다. 1회차(2002-12-07)부터 최신 회차까지 당첨 번호와 등수별 당첨금·당첨자 수·판매액 같은 회차 상세를 JSON 파일 하나로 제공하고, GitHub Actions 크롤러가 매주 새 회차를 자동으로 추가합니다.

[![Weekly Lotto Data Update](https://github.com/JunKwon91/lotto-data/actions/workflows/weekly-update.yml/badge.svg)](https://github.com/JunKwon91/lotto-data/actions/workflows/weekly-update.yml)
![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=node.js)
![Playwright](https://img.shields.io/badge/Playwright-Chrome-2EAD33?logo=playwright)
![License](https://img.shields.io/badge/license-MIT-blue)

## 관련 저장소·문서

| 링크 | 내용 |
|---|---|
| [lotto-stats](https://github.com/JunKwon91/lotto-stats) | 이 데이터를 쓰는 React Native 통계 앱 |
| [앱 기획서](https://junkwon91.github.io/lotto-stats/) | 데이터 파이프라인을 포함한 앱 전체 기획 |
| [결과 보고서](https://junkwon91.github.io/lotto-stats/report.html) | 개발 결과, 문제 해결 기록, 회고 |
| [DECISIONS.md](DECISIONS.md) | 이 저장소의 설계 결정 기록(ADR) |

## 이 저장소의 역할

LottoStats 앱에는 백엔드 서버가 없습니다. 이 저장소가 데이터의 단일 소스이고, `data/lotto-history.json`의 GitHub raw URL이 사실상 API 역할을 합니다. 새 회차가 나와도 이 저장소만 갱신되면 되므로 앱을 다시 배포할 필요가 없습니다.

```mermaid
flowchart LR
    A["동행복권 결과 페이지"] -->|"Playwright · Chrome"| B["GitHub Actions<br/>매주 토 22:00 KST"]
    B -->|"누락 회차만 수집 후 commit·push"| C["data/lotto-history.json"]
    C -->|"raw URL fetch"| D["LottoStats 앱"]
    B -.->|"실패 시"| E["GitHub 이슈 자동 생성"]
```

| 항목 | 내용 |
|---|---|
| 범위 | 1회차(2002-12-07)부터 최신 회차까지, 최신 회차 번호는 파일의 `latestRound` |
| 회차 상세 | 전 회차에 등수별 당첨금·당첨자 수, 총 당첨자·당첨금·판매액 포함. 1등 게임 유형(`firstWinMethod`)은 262회차부터 |
| 파일 | 단일 JSON 약 1.1MB, 앱이 한 번 받아 캐시하는 구조 |
| 검증 | 번호 범위(1~45)·형식 검사, 저장 전 `Σwinners === totalWinners` 정합 검사, 초기 적재분은 smok95/lotto와 교차 대조 |

## 사용법

Raw URL
```
https://raw.githubusercontent.com/JunKwon91/lotto-data/main/data/lotto-history.json
```

```javascript
const response = await fetch(
  'https://raw.githubusercontent.com/JunKwon91/lotto-data/main/data/lotto-history.json'
);
const { data, latestRound, updatedAt } = await response.json();
```

## 데이터 형식

```json
{
  "updatedAt": "2026-06-27T13:00:00.000Z",
  "latestRound": 1230,
  "data": [
    {
      "drawNo": 1230,
      "date": "2026-06-27",
      "numbers": [3, 8, 9, 22, 28, 42],
      "bonusNo": 45,
      "prizes": [
        { "rank": 1, "winners": 16, "prizePerWinner": 1771357196 },
        { "rank": 2, "winners": 90, "prizePerWinner": 52484658 },
        { "rank": 3, "winners": 3336, "prizePerWinner": 1415953 },
        { "rank": 4, "winners": 168902, "prizePerWinner": 50000 },
        { "rank": 5, "winners": 2770957, "prizePerWinner": 5000 }
      ],
      "totalWinners": 2943301,
      "totalPrize": 60088838564,
      "totalSales": 120177677000,
      "firstWinMethod": { "auto": 15, "manual": 1, "semiAuto": 0 }
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `drawNo` | number | 회차 번호 |
| `date` | string | 추첨일 (ISO 8601, YYYY-MM-DD) |
| `numbers` | number[] | 당첨 번호 6개 (오름차순) |
| `bonusNo` | number | 보너스 번호 |
| `prizes` | object[] | 1~5등 당첨 정보 (아래 표) |
| `totalWinners` | number | 총 당첨자 수 (전 등수 합) |
| `totalPrize` | number | 총 당첨금액 (원, 등수별 당첨금 합) |
| `totalSales` | number | 총 판매액 (원) |
| `firstWinMethod` | object | 1등 게임 유형별 수 (아래 표) |

`prizes[]` 항목:

| Field | Type | Description |
|-------|------|-------------|
| `rank` | number | 등수 (1~5) |
| `winners` | number | 해당 등수 당첨자 수 (없으면 0) |
| `prizePerWinner` | number | 1인당 당첨금 (원) |

`firstWinMethod`:

| Field | Type | Description |
|-------|------|-------------|
| `auto` | number | 자동 |
| `manual` | number | 수동 |
| `semiAuto` | number | 반자동 |

`prizes` 이하 필드는 옵셔널이다. 원천이 상세를 제공하지 않는 초기 일부 회차에는 없을 수 있으며, 특히 `firstWinMethod`는 262회차부터 제공된다. 소비 측은 이들 필드를 `undefined` 가능으로 다뤄야 한다.

## 자동 갱신

매주 토요일 22:00 KST(13:00 UTC)에 [GitHub Actions](.github/workflows/weekly-update.yml)가 실행됩니다. 추첨 후 약 1.5시간 뒤입니다.

1. 1회차 추첨일을 기준으로 이론상 현재 회차를 계산하고, 저장된 `latestRound`와의 차이만큼만 수집합니다.
2. 회차 사이에 1초씩 쉬고, 차이가 10주를 넘으면 데이터 이상으로 보고 중단합니다.
3. 데이터가 바뀌었을 때만 커밋·푸시합니다.
4. 어느 단계든 실패하면 실패 일시·로그 링크·원인 후보·대응 순서를 담은 이슈를 자동으로 만듭니다.

수집 코드는 `scripts/`에 있습니다.

| 파일 | 역할 |
|---|---|
| `scripts/update.js` | 수집할 회차 계산, 순차 수집, 종료 코드 관리 |
| `scripts/crawl-dhlottery.js` | 결과 페이지 안에서 API를 호출해 한 회차를 받아 정규화·검증 |
| `scripts/lotto-store.js` | 병합·정렬·저장(주간 갱신과 백필이 같은 경로를 사용) |

로컬에서는 `npm ci` 후 `npm run update`로 같은 갱신을 실행할 수 있습니다(시스템에 Chrome 필요).

## 주요 문제 해결

운영하면서 부딪힌 문제와 판단입니다. 자세한 배경은 [DECISIONS.md](DECISIONS.md)에 있습니다.

- **사이트 리뉴얼과 비브라우저 차단 (ADR-07)** — 2026년 1월 동행복권 사이트가 SPA로 바뀌면서 기존 HTML 파싱이 404가 됐고, 새 JSON API는 axios·curl 요청을 막았습니다. Playwright로 실제 결과 페이지를 연 뒤 그 페이지 안에서 같은 origin의 API를 호출하는 방식으로 바꿨습니다.
- **IP 차단으로 오진했던 봇 방어 (ADR-15)** — 대량 수집 중 접속이 막혀 처음에는 IP 스로틀로 판단했습니다. 같은 IP의 일반 브라우저, 다른 사이트, 번들 Chromium의 헤드리스·헤디드를 하나씩 나눠 확인해 브라우저 지문 차단이 원인임을 찾았고, 시스템 Chrome 채널로 전환했습니다.
- **원천 데이터 오류 보정 (ADR-12)** — 원천의 총 당첨금액 필드가 1~260회차에서 총 판매액과 같은 잘못된 값이었습니다. 원천값 대신 등수별 `당첨자 수 × 1인당 당첨금`의 합으로 계산해 전 회차를 같은 정의로 맞췄습니다.
- **필드 의미 확정 (ADR-13)** — 1등 게임 유형 필드는 인덱스 의미가 문서화돼 있지 않아, 10개 회차 실측과 smok95 데이터 6개 회차를 대조해 자동·수동·반자동 매핑을 확정했습니다.
- **끝나지 않는 수집 프로세스 (ADR-10)** — 수집을 마쳐도 열린 브라우저가 Node 프로세스를 붙잡아 Actions가 타임아웃까지 매달렸습니다. 브라우저를 명시적으로 닫고 종료 코드로 끝내도록 바꿨습니다.
- **전 회차 백필 (ADR-16)** — 스키마 확장 후 전 회차를 다시 수집할 때, 저장 로직을 주간 갱신과 공유하고 네트워크 오류만 재시도하며 체크포인트에서 이어받도록 만들어 최종 실패 0건으로 끝냈습니다.

## 출처

초기 데이터(1~1223회차)는 [smok95/lotto](https://github.com/smok95/lotto)에서 가져왔고, 이후 회차와 회차 상세는 동행복권(dhlottery.co.kr) 결과 페이지에서 수집합니다. 데이터 자체는 동행복권이 공개한 추첨 결과를 정리한 것입니다.

## 라이선스

MIT. 전문은 [LICENSE](LICENSE)를 참고하세요.
