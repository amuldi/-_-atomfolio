<div align="center">

# AtomFolio

**내 주식을 원자 하나로, 한눈에.**

투자 CSV, 직접 입력한 보유 종목, 실시간 시세, 실시간 시장 뉴스, 투자 시뮬레이션을<br>
가운데 포트폴리오에서 뻗어 나가는 원자 그림 하나로 묶어 보여주는 웹 투자 데이터 대시보드입니다.

[![Live](https://img.shields.io/badge/Live-atomfolio.vercel.app-111111?logo=vercel&logoColor=fff)](https://atomfolio.vercel.app)
![Tests](https://img.shields.io/badge/tests-240%20passing-2F7A55)
![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=111)
![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?logo=vite&logoColor=fff)
![Three.js](https://img.shields.io/badge/Three.js-0.168-000000?logo=three.js&logoColor=fff)
![Postgres](https://img.shields.io/badge/Postgres-Neon-4169E1?logo=postgresql&logoColor=fff)

**[배포 사이트](https://atomfolio.vercel.app)** · [예시 데이터](samples/demo/) · [실행 방법](#실행-방법) · [API 요약](#api-요약)

<img src="docs/assets/atomfolio-current-atomview.jpg" alt="AtomFolio 메인 원자 화면" width="100%" />

</div>

<br>

| | |
| --- | --- |
| **원자 하나 = 포트폴리오 하나** | 가운데가 내 자산 전체, 전자 하나가 종목 하나, 전자 크기가 보유 수량 |
| **색과 빛으로 손익** | 수익은 빨강, 손실은 파랑. 많이 벌거나 잃을수록 더 밝게 빛남 |
| **CSV 그대로** | 증권사마다 다른 CSV 양식을 앱이 알아서 해석 |
| **유명인 포트폴리오** | 버핏·국민연금·ARK·삼성전자 최대주주 등 공개 공시 98곳을 같은 원자로 보고, 내 포트폴리오와 맞대 봄 |
| **요약·비교·모의 투자·실시간 뉴스** | 점수, 이번 달 변화, 포트폴리오 비교, 슬라이더 시뮬레이션·충격 테스트, 실시간 시장 뉴스를 한 화면 흐름에서 |

## 목차

1. [배포와 저장소](#배포와-저장소)
2. [사용 기술](#사용-기술)
3. [개발 목적](#개발-목적)
4. [실행 화면](#실행-화면)
5. [주요 기능](#주요-기능)
6. [오픈소스와 데이터 출처](#오픈소스와-데이터-출처)
7. [계산식](#계산식)
8. [설정 정책](#설정-정책)
9. [아키텍처](#아키텍처)
10. [데이터 흐름](#데이터-흐름)
11. [파일 구조](#파일-구조)
12. [주요 개선 및 품질 포인트](#주요-개선-및-품질-포인트)
13. [구현하면서 어려웠던 부분](#구현하면서-어려웠던-부분)
14. [실행 방법](#실행-방법)
15. [환경 변수와 배포](#환경-변수와-배포)
16. [API 요약](#api-요약)
17. [검증](#검증)
18. [주의사항](#주의사항)

## 배포와 저장소

- 배포 주소: [https://atomfolio.vercel.app](https://atomfolio.vercel.app)
- GitHub 저장소: [https://github.com/amuldi/-_-atomfolio](https://github.com/amuldi/-_-atomfolio)

## 사용 기술

| 영역 | 기술 |
| --- | --- |
| 화면 | ![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=111) ![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?logo=vite&logoColor=fff) ![JavaScript](https://img.shields.io/badge/JavaScript-ESM-F7DF1E?logo=javascript&logoColor=111) |
| 원자 3D 장면 | ![Three.js](https://img.shields.io/badge/Three.js-0.168-000000?logo=three.js&logoColor=fff) |
| 서버 | ![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=node.js&logoColor=fff) ![Vercel](https://img.shields.io/badge/Vercel-Functions-000000?logo=vercel&logoColor=fff) |
| 로그인·저장 | ![Clerk](https://img.shields.io/badge/Clerk-Auth-6C47FF?logo=clerk&logoColor=fff) ![Postgres](https://img.shields.io/badge/Postgres-Neon%20Ready-4169E1?logo=postgresql&logoColor=fff) |
| 테스트·품질 | `node --test` · ESLint · Prettier |

## 개발 목적

투자 데이터는 생각보다 보기 어렵습니다. 증권사 CSV는 종목명, 티커, 매수가, 보유수량, 수익률, 날짜가 파일마다 다르게 들어오고, 한국 ETF나 미국 주식은 이름과 줄임말도 제각각입니다. 여러 계좌를 쓰면 같은 종목이 여러 줄로 반복되기도 합니다.

단순히 CSV를 표나 파이차트로 보여주는 데서 그치지 않고, **“내 포트폴리오가 어떤 모양인지 바로 보는 화면”**을 목표로 보유 종목을 하나씩 원자 궤도의 전자처럼 배치하고 중심에는 전체 포트폴리오를 두는 방식으로 설계했습니다.

<table>
  <tr>
    <th width="50%">노트에 그린 초기 구상</th>
    <th width="50%">구현된 원자 화면</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/atomfolio-concept-sketch.png" alt="초기 손그림 구상" width="260"></td>
    <td align="center"><img src="docs/assets/atomfolio-current-glow.jpg" alt="원자 화면 확대: 손익이 큰 종목이 빛나는 모습" width="100%"></td>
  </tr>
</table>

AtomFolio의 목표는 세 가지입니다.

- CSV 파일을 앱 양식에 맞추게 하지 않고, 앱이 다양한 CSV를 자동으로 해석한다.
- 수익률, 손실, 자산 비중, 점수, 실시간 뉴스, 시뮬레이션을 한 화면 흐름 안에서 부드럽게 탐색한다.
- 저장한 포트폴리오는 다음 방문에도 이어지고, 날짜가 지나면 손익 기록이 날짜별로 누적된다.

## 실행 화면

> [!NOTE]
> 아래 스크린샷은 [`samples/demo/`](samples/demo/)의 예시 포트폴리오를 불러와 촬영한 화면이며 실제 계좌 데이터가 아닙니다.

### 메인 포트폴리오

보유 종목을 중앙 포트폴리오에서 뻗어 나가는 전자 노드로 배치했습니다. 수익은 빨간색, 손실은 파란색으로 통일해 한국 투자자가 익숙한 손익 색상 체계를 따릅니다. 60fps 3D 회전과 관성 글라이드를 지원하며, 오른쪽 위에는 빠른 검색(`⌘K`)이 있습니다.

원자 하나에 다음과 같은 정보를 담습니다.

| 표시 | 뜻 |
| --- | --- |
| 가운데 핵 + 위에 걸린 이름표 | 포트폴리오 전체. 이름표에 총 평가금액·수익률·상위 종목 비중 표시. 중앙 클릭으로 필터 해제 또는 시세 새로고침(빛 파동) |
| 전자 하나 | 보유 종목 하나. 클릭하면 드래그 가능한 상세 카드가 최상단 레이어로 열림 |
| 전자 크기 | 보유 수량에 비례. 수량이 없는 CSV는 비중 기준으로 크기를 정하고, 원근 왜곡을 완화해 크기 계층을 유지 |
| 전자 안쪽 색 | 매수가 대비 수익률. 수익 빨강, 손실 파랑, 클수록 진하게 표현 |
| 전자 주변 빛 | ±3%를 넘는 종목부터 빨강/파랑 빛이 번지고, 손익이 클수록 넓고 밝게 빛남 |
| 주황 점선 테 | 입력값 확인 필요 (아래 [입력 오류 표시](#12-입력-오류-표시) 참고) |
| 손글씨 라벨 | 종목명과 `비중 · ▲/▼수익률`. 긴 영문 ETF 접미사는 스테이지에서 자동 축약해 겹침을 방지 (상세·호버 카드에는 정식 명칭 유지) |
| 하단 카테고리 연결 배지 | 카테고리 필터 활성 시 현재 연결 기준과 연결 종목 수 표시 (`×`로 상세를 닫아도 유지, 중앙 클릭 또는 필터 재클릭으로 해제) |

### 도구 패널

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/assets/atomfolio-current-summary.jpg" alt="AtomFolio 요약 도구"><br>
      <b>요약</b> · 카테고리 필터, 날짜별 손익 히트맵, 성향별 포트폴리오 점수, 자산 비중, 이번 달 변화를 함께 확인합니다.
    </td>
    <td width="50%" valign="top">
      <img src="docs/assets/atomfolio-current-compare.jpg" alt="AtomFolio 포트폴리오 비교"><br>
      <b>비교</b> · 모든 포트폴리오의 수익률, 점수, 최대 비중 종목, 집중도를 한 표에서 나란히 봅니다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/assets/atomfolio-current-simulation.jpg" alt="AtomFolio 투자 시뮬레이션"><br>
      <b>투자 시뮬레이션</b> · 투자 성향·월 투자금·투자 기간을 부드러운 슬라이더와 직접 입력으로 조절하고, 고급 실험에서 시장 시나리오·충격 테스트·리밸런싱 결과를 각각 따로 비교합니다.
    </td>
    <td width="50%" valign="top">
      <img src="docs/assets/atomfolio-current-news.jpg" alt="AtomFolio 시장 뉴스"><br>
      <b>실시간 시장 뉴스</b> · 백그라운드 프리페치와 SWR 캐시, 30초 자동 갱신으로 국내·해외 증시 뉴스를 빠르게 불러옵니다.
    </td>
  </tr>
</table>

### 유명인 포트폴리오

왼쪽 레일의 **유명인** 탭에서 투자자·기관·기업인·커뮤니티·펀드·한국 상장사의 공개 포트폴리오를 검색하면, 내 원자와 같은 모습으로 메인 무대에 그려집니다. **비교하기**를 누르면 내 원자가 함께 들어와 공통 종목끼리 빛의 선으로 이어집니다. 자세한 내용은 [10-1. 유명인 포트폴리오](#10-1-유명인-포트폴리오)를 참고하세요.

<table>
  <tr>
    <td width="50%"><img src="docs/assets/atomfolio-famous-investor.jpg" alt="워런 버핏의 포트폴리오"><br><sub>워런 버핏 (SEC 13F). 전자 색은 공시 이후 주가 변동</sub></td>
    <td width="50%"><img src="docs/assets/atomfolio-famous-compare.jpg" alt="내 포트폴리오와 비교"><br><sub>내 포트폴리오와 비교: 공통 종목을 선으로 연결</sub></td>
  </tr>
  <tr>
    <td><img src="docs/assets/atomfolio-famous-korea-dart.jpg" alt="삼성전자 최대주주 지분"><br><sub>삼성전자 최대주주·특수관계인 (금감원 DART)</sub></td>
    <td><img src="docs/assets/atomfolio-famous-community.jpg" alt="레딧 WSB 언급 순위"><br><sub>레딧 WSB 24시간 언급 순위</sub></td>
  </tr>
</table>

### 빠른 검색 (`⌘K`)

"뉴스", "설정", "모의"처럼 화면 이름을 입력하면 그 화면으로 바로 이동합니다. 이름·티커로 검색하면 모든 포트폴리오를 가로질러 한 번에 결과가 뜨며, 같은 종목이 여러 포트폴리오에 흩어져 있어도 소속 계좌와 함께 보여줍니다.

<img src="docs/assets/atomfolio-current-commandpalette.jpg" alt="AtomFolio 빠른 검색" width="100%">

## 주요 기능

| | 기능 | 한 줄 요약 |
| --- | --- | --- |
| 1 | [포트폴리오 생성과 저장](#1-포트폴리오-생성과-저장) | CSV 업로드·직접 입력, 브라우저와 서버에 저장 |
| 2 | [CSV 구조 자동 추론](#2-csv-구조-자동-추론) | 증권사마다 다른 양식을 표준 필드로 해석 |
| 3 | [한국 투자자용 종목 검색](#3-한국-투자자용-종목-검색) | `삼전`, `005930`, `Samsung`을 같은 종목으로 |
| 4 | [실시간 시장 정보](#4-실시간-시장-정보) | 다중 시세 소스로 현재 수익률 재계산 |
| 5 | [날짜별 손익 히트맵](#5-날짜별-손익-히트맵) | 날짜마다 수익 빨강 / 손실 파랑 |
| 6 | [자산 비중 도넛](#6-자산-비중-도넛) | 종목별 비중과 가중 평균 수익률 |
| 7 | [포트폴리오 점수](#7-포트폴리오-점수) | 6개 축, 성향 4개의 종합 점수 |
| 8 | [투자 시뮬레이션](#8-투자-시뮬레이션) | 부드러운 슬라이더 복리 예상 + 시장 시나리오·충격 테스트·리밸런싱 결과 분리 |
| 9 | [실시간 시장 뉴스](#9-실시간-시장-뉴스) | 병렬 수집·프리페치·SWR 캐시·30초 자동 갱신 + 지난 기사 아카이브 |
| 10 | [포트폴리오 비교](#10-포트폴리오-비교) | 모든 포트폴리오를 한 표에서 비교 |
| 10-1 | [유명인 포트폴리오](#10-1-유명인-포트폴리오) | SEC·DART·커뮤니티 공개 포트폴리오 98곳 탐색 및 비교 |
| 11 | [이번 달 변화](#11-이번-달-변화) | 지난달 대비 변화와 많이 번·잃은 종목 |
| 12 | [입력 오류 표시](#12-입력-오류-표시) | 잘못 넣은 값에 주황 점선 테, 버튼 한 번으로 고치기 |
| 13 | [편의 기능 및 인터랙션](#13-편의-기능-및-인터랙션) | 카테고리 연결 유지, 실행 취소, 60fps 전환, PWA |
| 14 | [예시 데이터](#14-예시-데이터) | 바로 올려 볼 수 있는 CSV 8개 + 입력 오류 연습용 1개 |

### 1. 포트폴리오 생성과 저장

- CSV, TSV, TXT 파일을 업로드해 포트폴리오를 생성합니다.
- CSV 없이도 포트폴리오 이름을 입력해 빈 포트폴리오를 만들 수 있습니다.
- 직접 종목을 추가해 현재 포트폴리오에 붙이거나 새 포트폴리오를 만들 수 있습니다.
- 브라우저 `localStorage`에 먼저 저장하고, 서버 API를 통해 저장소에도 동기화합니다.
- 저장한 뒤 날짜가 지나면 마지막 저장일 이후 지난 날짜만큼 손익 스냅샷을 자동으로 누적합니다.
- 동일한 날짜와 동일한 종목 스냅샷은 중복 생성하지 않습니다.
- 종목을 찾지 못한 파일은 이유를 안내하며, 제목 줄이 없는 파일의 일반 문장 줄은 종목으로 오인하지 않습니다.

### 2. CSV 구조 자동 추론

- 고정 템플릿을 요구하지 않습니다.
- `종목명`, `상품명`, `ticker`, `symbol`, `매수가`, `수량`, `수익률`, `평가일`처럼 다른 컬럼명을 표준 필드로 매핑합니다.
- 구분자와 헤더 위치를 자동 추론하고, 한국어 CSV의 UTF-8 / EUC-KR 인코딩을 처리합니다.
- 날짜별 반복 행은 화면용 최신 보유 종목과 시계열 원본 데이터(`timelineItems`)로 분리해 유지합니다.

### 3. 한국 투자자용 종목 검색

- 한글명, 영문명, 티커, 줄임말을 모두 검색합니다.
- 예: `삼성전자`, `삼전`, `005930`, `Samsung`을 같은 종목 후보로 다룰 수 있습니다.
- ETF 브랜드와 한국식 표현을 인식합니다 (예: `타이거`, `TIGER`, `KODEX`, `미국S&P500`, `QQQM`).
- 채권, 금, 현금성 자산, 리츠, 배당 ETF처럼 주식 외 자산도 자산군별로 분류합니다.

### 4. 실시간 시장 정보

- 한국 종목은 KIS Open API(설정 시) → 네이버 증권 모바일 API와 미래에셋 시세 프록시 동시 경쟁 → Yahoo Finance 차트 API → Stooq 순서로 조회합니다.
- 한국 종목은 `.KS`, `.KQ` 접미사를 함께 고려합니다.
- 시세가 확인되면 매수가와 보유수량을 기준으로 현재 평가금액과 수익률을 다시 계산합니다.
- 시세 갱신이 일부 실패해도 저장된 현재가를 유지하고, 새 시세를 받은 종목만 안전하게 갱신합니다.
- 브라우저는 같은 종목의 진행 중이거나 최근(30초) 조회 결과를 재사용하며, 서버가 `429`로 응답하면 불필요한 재요청을 중단합니다.

### 5. 날짜별 손익 히트맵

- 날짜가 있는 원본 데이터는 `timelineItems`에 유지합니다.
- 날짜가 없는 보유 데이터도 저장일 이후 날짜가 지나면 일별 스냅샷으로 누적됩니다.
- 히트맵은 수익을 빨간색, 손실을 파란색으로 표시하며, 셀 위에 hover하면 해당 날짜의 손익 정보를 확인할 수 있습니다.

### 6. 자산 비중 도넛

- 명시적 비중 컬럼이 있으면 우선 사용하고, 없으면 평가금액 → 매수가×수량 → 균등 비중 순서로 계산합니다.
- 중앙에는 매입금액 기준 가중 평균 총 수익률을 표시합니다.
- 수익은 빨간색, 손실은 파란색으로 앱 전체 색상 규칙을 통일했습니다.

### 7. 포트폴리오 점수

6개 축으로 포트폴리오를 평가합니다.

| 축 | 설명 |
| --- | --- |
| 수익성 | 평균 수익률, 수익 종목 비율, 하방 변동성 |
| 수익 안정성 | 손실 종목 비율, 변동성, 방어형 자산 비중 |
| 투자 타이밍 | 매수일 분산, 월별 분산, 투자 기간 |
| 포트폴리오 구성 | 자산군, 분야, 지역, 스타일의 균형 |
| 위험관리 | 고위험 집중도, 방어형 비중, 자산 집중도 |
| 분산투자 | 종목 수, 자산군 수, 지역과 분야 분산 |

여섯 축 점수는 투자 성향과 무관하게 같고, 성향은 종합 점수를 낼 때의 가중치만 바꿉니다. 성향 버튼 네 개(균형형·성장형·안정형·공격형)에 각 성향의 종합 점수를 한꺼번에 보여주며, 포트폴리오가 둘 이상이면 실선(현재 포트폴리오) 위에 점선(전체 합산)을 겹쳐 비교합니다.

### 8. 투자 시뮬레이션

- **장기 적립식 예상**: `투자 성향(예상 연 수익률)`, `월 투자금`, `투자 기간`을 부드러운 60fps 슬라이더와 우측 직접 입력창으로 동시에 조절해 예상 최종 금액·총 납입금·예상 수익·누적 수익률을 즉시 계산합니다.
- **같은 조건 비교**: 안정(연 4%)·기본(연 7%)·공격(연 10%) 결과를 카드로 비교하고, 카드를 눌러 해당 수익률로 바로 이동할 수 있습니다.
- **고급 실험 (독립 결과 표시)**:
  - **시장 시나리오**: 전체 시장, 미국 자산, 기술주, 금/현금, 채권, 리츠(2×3 그리드)의 충격을 직접 입력해 종목별 예상 손익을 계산합니다.
  - **충격 테스트**: `기술주 급락`, `금리 상승`, `환율 급등`, `글로벌 경기침체`, `방어장세` 프리셋을 원클릭으로 실행합니다. 시장 시나리오 결과와 별도 카드로 동시에 표시되어 서로 덮어쓰지 않고 비교할 수 있으며, 각 결과 카드는 개별 `×` 버튼으로 닫을 수 있습니다.
  - **리밸런싱 실험**: 목표 자산 비중을 입력해 현재 비중 대비 매수·매도 필요 금액과 위험 점수 변화를 비교합니다.
- 투자 조언이 아니라 사용자가 입력한 가정에 따른 참고용 계산 도구입니다.

### 9. 실시간 시장 뉴스

- 국내(네이버 금융·네이버 뉴스 검색)와 해외(Bing News RSS, 설정 시 Finnhub) 피드를 **병렬 수집**해 응답 대기 시간을 줄였습니다.
- 서버에 **45초 Fresh / 10분 Stale-While-Revalidate 캐시**와 동시 요청 병합을 적용해 캐시 적중 시 수 밀리초 내에 응답하고 뒤에서 최신 기사를 갱신합니다.
- 앱 진입 후 백그라운드에서 뉴스를 미리 프리페치해 `뉴스` 탭을 열 때 즉시 기사가 표시되며, 30초 주기로 실시간 자동 갱신하고 브라우저 탭 복귀 시 바로 최신 상태를 반영합니다.
- 티커, 종목명, 테마, 날짜 키워드로 검색할 수 있으며, 외부 뉴스 제공자가 모두 실패해도 서버에 보관된 지난 기사(뉴스 아카이브)를 fallback으로 제공합니다.

### 10. 포트폴리오 비교

- 비교 탭에서 모든 포트폴리오를 한 표에 놓고 수익률, 점수, 최대 비중 종목, 집중도(실질 종목 수)를 나란히 비교합니다.
- 행을 누르면 해당 포트폴리오로 부드럽게 전환됩니다(포트폴리오가 2개 이상일 때 표시).

### 10-1. 유명인 포트폴리오

왼쪽 레일의 **유명인** 탭(`src/components/tool-drawer/GuruPanel.jsx`)에서 공개 공시 98곳을 한곳에서 보고 내 포트폴리오와 맞대 볼 수 있습니다.

<table>
  <tr>
    <td width="50%"><img src="docs/assets/atomfolio-famous-investor.jpg" alt="워런 버핏의 포트폴리오가 메인 무대에 원자로 그려진 화면"><br><sub>고른 투자자의 포트폴리오가 메인 무대에 같은 원자 형태로 그려집니다. 전자 색은 공시 이후 주가 변동입니다.</sub></td>
    <td width="50%"><img src="docs/assets/atomfolio-famous-compare.jpg" alt="내 포트폴리오와 버핏의 포트폴리오를 비교하는 화면, 공통 종목이 선으로 이어짐"><br><sub>비교하기: 내 원자가 함께 들어오고 공통 종목끼리 빛의 선으로 이어집니다.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/assets/atomfolio-famous-korea-dart.jpg" alt="삼성전자의 최대주주와 특수관계인 지분이 원자로 그려진 화면"><br><sub>한국 상장사: DART로 최대주주·특수관계인 지분을 원자로 보여줍니다.</sub></td>
    <td><img src="docs/assets/atomfolio-famous-community.jpg" alt="레딧 월스트리트베츠의 24시간 언급 상위 종목 화면"><br><sub>커뮤니티·밈: 레딧 WSB의 24시간 언급 순위.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/assets/atomfolio-famous-electron-card.jpg" alt="전자를 눌렀을 때 뜨는 종목 세부 카드"><br><sub>전자를 누르면 해당 종목의 비중, 내 비중, 시세가 한 카드에 나옵니다.</sub></td>
    <td><img src="docs/assets/atomfolio-famous-holding-detail.jpg" alt="내 보유 종목의 상세창: 평가금액, 비중, 매수가에서 현재가까지"><br><sub>내 보유 종목 상세 카드: 평가금액, 비중, 매수가→현재가 트랙, 전체 항목.</sub></td>
  </tr>
</table>

- **98곳 수록 + 전체 검색**: 투자자 30(버핏·달리오·캐시 우드·소로스·그리핀 등), 기관 22(국민연금·한국투자공사·한국은행·블랙록·뱅가드·골드만삭스·노르웨이 국부펀드 등), 기업인 15(젠슨 황·머스크·저커버그 등), 커뮤니티·밈 6(레딧 WSB, 의회 매매 추종 ETF 등), 펀드·ETF 12, 한국 13(삼성전자 등 12곳 + 국민연금 국내 주식). 목록에 없는 대상도 SEC 전체와 국내 상장사 3,944곳에서 바로 검색합니다.
- **데이터 출처**: SEC 13F(분기 보유), N-PORT(펀드 전체 보유), Form 4(기업인 매매), 레딧 언급(ApeWisdom), 금감원 OpenDART(한국 최대주주·5% 대량보유·임원 매매).
- **비교하기**: 공통 비중·섹터·지역·집중도 카드를 열고, 13F 공시는 직전 분기 대비 매매(신규·추가·축소·전량 매도)를 함께 표시합니다.
- 중심 원자를 누르면 시세(또는 공시)를 새로고침하며 중심에서 끝 전자까지 빛이 뻗어 나갑니다.
- 실시간 공시 조회에는 서버 환경 변수 `SEC_CONTACT_EMAIL`, `DART_API_KEY`가 필요하며, 미설정 시 번들 스냅샷으로 자동 동작합니다.

### 11. 이번 달 변화

요약 탭의 월간 카드는 **지난달 대비 변화**에 집중해 보여줍니다(`src/lib/monthlyDigest.js`).

- 평가금액·손익 변화액과 수익률 변화(%p)
- 최근 6개월 월말 수익률 막대
- 이번 달에 많이 번 종목 / 많이 잃은 종목 (두 달 모두 보유한 종목 기준 비교)
- 기록된 달이 하나뿐이면 누적 손익 기준으로 안내합니다.

### 12. 입력 오류 표시

잘못 입력한 값 하나가 전체 수익률을 왜곡하지 않도록, 의심스러운 종목에 주황 점선 테와 `⚠` 라벨을 붙이고 상단 이름표에 "확인 필요 N종목"을 표시합니다(`src/lib/holdingIssues.js`).

- 수량이 비어 있음
- 매수가가 현재가와 크게 다름 (손실 쪽 5배, 수익 쪽 10배 초과)
- 가격 정보 없이 수익률만 ±1000%를 넘음

**버튼 한 번으로 고치기** — 종목 상세 카드에서 올바른 값을 계산해 제안하고, 버튼 클릭 한 번으로 해당 종목의 기록에 바로 반영합니다(`suggestHoldingFix`).

| 상황 | 고치는 방법 |
| --- | --- |
| 매수가가 현재가와 크게 다르지만 기록된 수익률은 정상 범위 | `매수가 = 현재가 ÷ (1 + 수익률/100)` |
| 매수가를 다른 통화로 입력함 (달러 종목에 원화 가격 등) | 환율로 변환해 현재가와 일치하는 쪽으로 보정 |
| 수량이 비었지만 평가금액이 있음 | `수량 = 평가금액 ÷ 현재가` |

### 13. 편의 기능 및 인터랙션

- **카테고리 연결 유지**: 카테고리 필터 활성 상태에서 전자를 눌러 상세 카드를 확인한 뒤 `×`로 닫거나 스크롤·드래그해도 같은 카테고리 연결이 풀리지 않습니다. 원자 중앙 클릭 또는 활성 필터 버튼 재클릭으로만 해제됩니다.
- **최상단 상세 카드**: 종목 상세 카드는 상단 자산 이름표 및 `빠른 검색 ⌘K` 버튼보다 높은 레이어에 표시되어 자유롭게 드래그해도 가려지지 않습니다.
- **부드러운 60fps 전환**: 원자 회전, 포트폴리오 전환(dissolve/materialize), 도구 서랍 슬라이드, 탭 전환 모두 GPU 합성 기반으로 끊김 없이 동작합니다.
- **실행 취소 & 상태 복원**: 종목·포트폴리오 삭제 직후 실행 취소 바를 제공하며, 새로고침해도 마지막으로 보던 포트폴리오를 복원합니다.
- 이용약관·개인정보처리방침 페이지와 PWA 홈 화면 설치를 지원합니다.

### 14. 예시 데이터

> [!TIP]
> 처음 실행해 본다면 [`samples/demo/`](samples/demo/)의 CSV를 그대로 드래그 앤 드롭으로 올려 보세요.

`samples/demo/`에 시연용 포트폴리오 CSV 8개(각 10~12종목)와 입력 오류 연습용 파일 1개(`입력 오류 예시.csv`)가 준비되어 있습니다. 월말 스냅샷 기록이 함께 들어 있어 "이번 달 변화"와 날짜별 손익 히트맵, 입력 오류 원클릭 수정까지 바로 체험할 수 있습니다. 자세한 구성은 [samples/demo/README.md](samples/demo/README.md)를 참고하세요.

## 오픈소스와 데이터 출처

### 사용한 오픈소스

| 이름 | 라이선스 | 어디에 어떻게 쓰나 |
| --- | --- | --- |
| [React](https://react.dev) 18 / React DOM | MIT | 화면 전체. 원자 장면, 도구 패널(요약·비교·유명인·모의·뉴스), 빠른 검색, 설정 UI (`src/App.jsx`, `src/components/*`) |
| [Vite](https://vitejs.dev) 5 + `@vitejs/plugin-react` | MIT | 개발 서버(`/api` 프록시)와 프로덕션 번들 빌드. Three.js·Clerk 청크 분리 (`vite.config.js`) |
| [Three.js](https://threejs.org) 0.168 | MIT | 원자의 3D 쿼터니언 회전, 원근, 깊이 계산 및 좌표 투영 (`src/scene/*`, `src/utils/scene.js`) |
| [`@clerk/clerk-react`](https://github.com/clerk/javascript) · [`@clerk/backend`](https://github.com/clerk/javascript) | MIT (SDK) | 커스텀 로그인/회원가입 UI(`useSignIn`/`useSignUp`)와 서버 세션 토큰 검증(`verifyToken`) |
| [`@neondatabase/serverless`](https://github.com/neondatabase/serverless) | MIT | 서버리스 환경에서 Neon Postgres에 접속해 포트폴리오·업로드 이력 저장 (`server/postgresPortfolioStore.mjs`) |
| [Gaegu](https://fonts.google.com/specimen/Gaegu) | OFL | 원자 라벨의 한글 손글씨 글꼴 |
| [ESLint](https://eslint.org) · [Prettier](https://prettier.io) · [knip](https://knip.dev) | MIT | 코드 정적 검사, 자동 포맷팅, 미사용 코드 점검 |
| Node.js `node:test` | MIT | 외부 테스트 프레임워크 없는 내장 테스트 러너 |

로그인(Clerk), 데이터베이스(Neon), 배포·서버 함수(Vercel)는 선택적으로 연동하는 클라우드 서비스입니다.

### 데이터 출처

시세·뉴스·검색 같은 시장 데이터는 브라우저가 외부 사이트를 직접 호출하지 않고 모두 AtomFolio 서버(`/api/*`)를 거쳐 캐시 후 전달합니다.

| 데이터 | 출처 (순서대로 시도) | 코드 |
| --- | --- | --- |
| **현재가·등락률·차트** | ① 한국 종목은 한국투자증권 KIS Open API(`KIS_APP_KEY` 설정 시) → ② 네이버 증권 모바일 API와 미래에셋 시세 프록시(설정 시) 동시 경쟁 → ③ Yahoo Finance 차트 API → ④ Stooq | `server/marketData/liveQuoteRouter.mjs`, `kisProvider.mjs`, `src/lib/liveMarketData.js` |
| **환율** | Yahoo Finance `USDKRW=X`, `{통화}KRW=X`. 마지막 성공 환율을 저장해 재사용 | `src/App.jsx`, `src/utils/currency.js` |
| **종목 검색·자동완성** | 네이버 증권 자동완성, Yahoo Finance 검색, 내장 한국 ETF·별칭 사전 | `/api/market/search`, `src/lib/securityKnowledge.js` |
| **종목 정보 보강** (자산군·지역·분야) | 내장 종목 사전, Wikidata(API·SPARQL), Yahoo Finance 검색 | `/api/securities/enrich`, `server/securityEnrichment.mjs` |
| **재무 정보** | 미국 SEC EDGAR(`company_tickers.json`, XBRL), OpenDART, Yahoo Finance | `/api/market/financials`, `src/lib/companyFinancials.js` |
| **실시간 시장 뉴스** | 네이버 금융 뉴스 + 네이버 뉴스 검색 + Bing News RSS 병렬 수집, Finnhub(설정 시). 모두 실패 시 뉴스 아카이브 | `/api/market/news`, `src/lib/marketNews.js`, `server/newsCache.mjs`, `server/newsArchive.mjs` |
| **유명인 포트폴리오** | ① SEC EDGAR(13F, N-PORT, Form 4, OpenFIGI) ② 금감원 OpenDART(최대주주·5% 대량보유·임원 매매, 국민연금) ③ ApeWisdom(레딧 언급) ④ Wikimedia Commons(자유 라이선스 이미지) | `server/secFilings.mjs`, `server/dartFilings.mjs`, `/api/gurus/*` |
| **내 포트폴리오** | 사용자가 업로드한 CSV 또는 직접 입력. `localStorage` 즉시 저장 후 서버(Neon Postgres 또는 로컬 JSON)에 동기화 | `server/portfolioStore.mjs` |

- 시세 응답은 서버에서 캐시하며(응답 캐시 10초, 공급자 캐시 60초), 모든 출처가 실패하면 마지막 성공 값을 `stale: true`와 함께 반환합니다.
- 한 출처가 연속 3회 실패하면 30초간 건너뛰는 서킷 브레이커를 적용했습니다.

## 계산식

모든 금액은 계산 전에 기준 통화(기본 원화)로 환산합니다. 수익률은 가능하면 실제 금액으로 다시 계산하고, CSV의 수익률 문자열은 가격 정보가 전혀 없을 때만 사용합니다(`src/lib/portfolioAnalyticsSummary.js`).

### 종목 하나

| 값 | 계산 |
| --- | --- |
| 매입금액 | `매수가 × 보유수량` (CSV에 매입금액이 있으면 우선 사용) |
| 평가금액 | `현재가 × 보유수량` (실시간 시세가 없을 때만 CSV 평가금액 사용) |
| 손익 | `평가금액 − 매입금액` |
| 수익률 | `손익 ÷ 매입금액 × 100` |
| 원화 환산 | `금액 × 환율` (비-KRW/USD 통화는 원화를 거쳐 교차 환산) |

$$
\text{수익률}(\%) = \frac{\text{현재가}\times\text{수량} - \text{매수가}\times\text{수량}}{\text{매수가}\times\text{수량}} \times 100
$$

### 포트폴리오 전체

| 값 | 계산 |
| --- | --- |
| 총 평가금액·총 매입금액·총 손익 | 종목별 값을 기준 통화로 환산해 합산 |
| 총 수익률 | `총 손익 ÷ 총 매입금액 × 100` (매입금액이 없으면 비중 가중 평균) |
| 비중 | `종목 평가금액 ÷ 총 평가금액` (평가금액 → 매입금액 → CSV 비중 → 균등 비중 순) |
| 비중 도넛 가운데 수익률 | 매입금액 비중 가중 평균 (`Σ손익 ÷ Σ매입금액`) |
| 집중도 (HHI) | `Σ 비중²` · 0.25 이상 높음, 0.12 이상 보통, 그 아래 낮음 |
| 실질 종목 수 | `1 ÷ HHI` |

### 이번 달 변화 (`src/lib/monthlyDigest.js`)

1. 스냅샷을 달별로 묶고, 한 달 안에서는 종목마다 **가장 마지막 기록 하나**만 유지합니다.
2. 달마다 `평가금액 합`, `손익 합`, `수익률 = 손익 합 ÷ 매입금액 합 × 100`을 구합니다.
3. 이번 달 − 지난달로 평가금액 변화, 손익 변화, 수익률 변화(%p)를 산출합니다.
4. 두 달 모두 보유한 종목만 `이번 달 손익 − 지난달 손익`으로 정렬해 많이 번·잃은 종목을 표시합니다.

### 날짜별 손익 히트맵 (`src/lib/portfolioHeatmap.js`)

날짜별 수익률 평균을 구하고, 기간 중 최대 절댓값 대비 비율로 색 농도를 결정합니다(최소 0.12, 최근 24주 표시).

### 포트폴리오 점수 (`src/lib/portfolioScoring.js`)

여섯 축을 각각 18~98점 범위로 계산한 뒤, 성향별 가중치로 종합 점수를 산출합니다.

<details>
<summary>재료 값과 여섯 축 공식 펼쳐 보기</summary>

**재료 값**

| 이름 | 계산 |
| --- | --- |
| 평균 수익률, 수익률 변동성 | 종목 수익률들의 평균과 표준편차 |
| 하락 변동성 | 손실 종목 수익률만의 표준편차 |
| 수익·손실 종목 비율 | 수익률 ≥ 0 / < 0 인 종목 수 ÷ 전체 |
| 실질 종목 수 | `1 ÷ Σ 비중²` |
| 종목 분산 | `(실질 종목 수 − 1) ÷ 11`, 0~1로 제한 (12종목이면 만점) |
| 집중 벌점 | `1 − (실질 종목 수 − 1) ÷ (종목 수 − 1)` |
| 분야·지역·스타일·자산군 분산 | 그룹 개수 ÷ 6 · 4 · 4 · 3, 0~1로 제한 |
| 균형 점수 | 정규화 엔트로피 `−Σ p·ln p ÷ ln(그룹 수)` |
| 고·중·저위험 비중, 방어형 비중 | 위험 등급 및 채권·원자재·배당·가치·금·필수소비재 비중 합 |
| 매수 시점 분산 | 서로 다른 매수 월·일 비율과 매수 기간(180일 기준)의 평균 |

**여섯 축**

| 축 | 공식 |
| --- | --- |
| 수익성 | `40 + 평균수익률×4.6 + 수익종목비율×24 − max(0, 변동성−8)×1.4 − 하락변동성×0.6` |
| 분산투자 | `18 + 종목분산×24 + 자산군분산×18 + 분야분산×16 + 지역분산×12 + 스타일분산×8 + 평균균형×18 − 집중벌점×8` |
| 위험관리 | `24 + 분산투자×0.26 + 저위험×18 + 중위험×8 + 방어형×16 − 고위험×14 − 집중벌점×16` |
| 포트폴리오 구성 | `22 + 정보충실도×0.2 + 자산군분산×20 + 자산군균형×14 + 분야균형×12 + 지역균형×10 + 종목분산×10` |
| 투자 타이밍 | `28 + 매수시점분산×42 + 종목분산×8 + 방어형×6` (매수일 없으면 `54 + 종목분산×6`) |
| 수익 안정성 | `70 − 변동성×4 + 수익종목비율×10 + 방어형×16 + 저위험×10 + 자산군분산×8 − 고위험×8 − 집중벌점×10 − 손실종목비율×8` |

</details>

**성향별 종합 점수 가중치**

| 축 | 균형형 | 성장형 | 안정형 | 공격형 |
| --- | ---: | ---: | ---: | ---: |
| 수익성 | 0.20 | 0.24 | 0.12 | 0.28 |
| 분산투자 | 0.22 | 0.22 | 0.18 | 0.24 |
| 위험관리 | 0.20 | 0.12 | 0.24 | 0.16 |
| 포트폴리오 구성 | 0.16 | 0.12 | 0.18 | 0.12 |
| 투자 타이밍 | 0.08 | 0.04 | 0.08 | 0.08 |
| 수익 안정성 | 0.14 | 0.26 | 0.20 | 0.12 |

### 투자 시뮬레이션 (`src/lib/digitalTwin.js`)

| 계산 | 공식 |
| --- | --- |
| 시장 시나리오 충격 | 종목마다 `충격 = 전체 + (미국이면 미국) + (기술주면 기술주) + (금·현금이면 금·현금) + (채권이면 채권) + (리츠면 리츠)`, −95%~+200%로 제한. `예상 금액 = 평가금액 × (1 + 충격/100)` |
| 충격 테스트 프리셋 | 미리 정한 충격값 묶음. 예: 기술주 급락 = 전체 −4%, 미국 −4%, 기술주 −18%, 금·현금 +5%, 채권 +10%, 리츠 −5% / 금리 상승 시 채권 −8% 반영 |
| 위험 점수 | `22 + 최대비중×26 + 기술주비중×22 + 미국비중×9 + 고위험비중×24 − 방어형(금·현금·채권·배당)비중×16`, 0~100 |
| 리밸런싱 | 주식·배당·금/현금·리츠·기타 현재 비중과 목표 비중의 차이, `필요 매매 금액 = (목표 − 현재) × 총 평가금액` |
| 적립식 복리 예상 | 월 수익률 `r = (1 + 연수익률)^(1/12) − 1`, 매달 `금액 = 금액 × (1 + r) + 월 투자금`. 슬라이더·직접 입력 + 연 4%(안정)·7%(기본)·10%(공격) 카드 비교 |

$$
\text{예상 금액}_{n} = \text{예상 금액}_{n-1}\times(1+r) + \text{월 투자금},\qquad r=(1+\text{연수익률})^{1/12}-1
$$

### 원자 그림 (`src/utils/scene.js`, `src/components/atom/washTone.js`)

| 표시 | 계산 |
| --- | --- |
| 표시 종목 수 | 평가금액 비중 상위 40개까지 전자로 표시하고, 초과 시 전체 종목 수를 안내 |
| 전자 반지름 | `3.2 + 13 × √(보유수량 ÷ 최대 보유수량)` (넓이가 수량에 비례, 수량 없으면 비중 기준) |
| 안쪽 색 진하기 | `√(min(1, 수익률 절댓값 ÷ 40))` → 40% 이상이면 최대 |
| 주변 빛 | `((수익률 절댓값 − 3) ÷ 37)^0.75`, 0~1로 제한 → 3% 이하 빛 없음, 40% 이상 최대 밝기 |
| 주황 점선 테 | 수량 누락, `매수가 ÷ 현재가 > 5` 또는 `현재가 ÷ 매수가 > 10`, 또는 가격 없이 수익률 ±1000% 초과 |

## 설정 정책

| 설정 | 옵션 | 역할 |
| --- | --- | --- |
| 언어 | 한국어, 영어 | 전체 UI 언어 |
| 기준 통화 | KRW, USD | 포트폴리오 기준 통화 표시 정책 |
| 날짜 기준 | 한국 시간, 내 기기 시간 | 일별 스냅샷과 뉴스·저장 시간 표시 기준 |
| 자동 저장 | 켜짐, 꺼짐 | 브라우저 저장과 서버 동기화 동작 |
| 일별 손익 누적 | 켜짐, 꺼짐 | 마지막 저장 이후 지난 날짜만큼 손익 스냅샷 생성 |
| 저장 상태 | 마지막 저장, 서버 동기화 | 현재 저장/동기화 상태 확인 |

## 아키텍처

```mermaid
flowchart LR
  User["사용자"]
  Browser["React 웹 UI\nApp.jsx + styles.css"]
  Tools["도구 서랍\n계좌 / 요약 / 비교 / 유명인 / 모의 / 뉴스 / 설정"]
  Parser["CSV 파서\nportfolioIngestionCore.js"]
  Knowledge["종목 지식\nsecurityKnowledge.js"]
  Analytics["분석 엔진\nheatmap / allocation / scoring / twin\nmonthlyDigest / holdingIssues"]
  Local["localStorage\n브라우저 캐시"]
  Api["Vercel Functions\napi/*"]
  Server["Node API 공통 로직\nserver/*"]
  Auth["Clerk 인증\nworkspaceAccess.mjs"]
  Store["저장소\nPostgres 또는 JSON fallback"]
  Router["시세 라우팅\nliveQuoteRouter.mjs"]
  NewsCache["뉴스 SWR 캐시 + 아카이브\nnewsCache.mjs / newsArchive.mjs"]
  Breaker["서킷 브레이커 + 공급자 경쟁\nliveMarketData.js"]
  KIS["KIS (공식 API)"]
  Fallback["Naver / Mirae / Yahoo / Stooq"]
  Alert["장애 알림\nalerting.mjs → Slack 웹훅(선택)"]

  User --> Browser
  Browser --> Tools
  Browser --> Parser
  Parser --> Knowledge
  Browser --> Analytics
  Tools --> Analytics
  Browser --> Local
  Browser --> Api
  Api --> Server
  Server --> Parser
  Server --> Knowledge
  Server --> Auth
  Server --> Store
  Server --> Router
  Server --> NewsCache
  Router --> KIS
  Router --> Breaker
  Breaker --> Fallback
  Router -.전면 장애.-> Alert
```

### 프런트엔드

- `src/App.jsx`: 앱 상태, 60fps 원자 애니메이션 루프, 포트폴리오 저장/복원, 카테고리 연결 상태, 빠른 검색, 설정.
- `src/styles.css`: 다크 톤 UI, 레이어 z-index 계층, 손익 색상 체계, 반응형 레이아웃, GPU 합성 탭·서랍 전환.
- `src/components/atom/`: 손그림 원자 렌더링(`AtomSketch`), 손익 빛 계산(`washTone.js`), 긴 ETF 라벨 축약.
- `src/components/panels/`: 종목 상세 카드(`AtomDetailPanel`), 투자 시뮬레이션(`DigitalTwinPanel`).
- `src/components/tool-drawer/`: 도구 서랍(`ToolSideDrawer`), 유명인 무대·비교(`GuruPanel`, `GuruStage`), 실시간 뉴스(`MarketNewsPanel`).
- `src/lib/*`: CSV 파싱, 종목 메타데이터 보강, 수익률·점수·히트맵·월간 변화·입력 오류·시뮬레이션·뉴스 계산 엔진.

### 백엔드

- `api/*`: Vercel 배포에서 동작하는 서버리스 API.
- `server/index.mjs` · `server/apiHandlers.mjs`: 로컬 개발 서버 및 공통 API 라우팅.
- `server/portfolioStore.mjs` · `server/postgresPortfolioStore.mjs`: 로컬 JSON / Neon Postgres 저장소 추상화.
- `server/workspaceAccess.mjs`: Clerk 세션 토큰 검증과 workspace 격리.
- `server/rateLimit.mjs`: IP 기준 슬라이딩 윈도우 레이트 리밋.
- `server/marketDataCache.mjs` · `server/newsCache.mjs`: 시세 응답 캐시 및 뉴스 SWR 캐시 + 요청 병합.
- `db/schema.sql`: user, workspace, member, portfolio, import history, snapshot 테이블 스키마.

### API 남용 방어

<details>
<summary>펼쳐 보기 — 레이트 리밋, 시세·뉴스 캐시, 서킷 브레이커, 장애 알림</summary>

외부 API 비용과 가용성을 보호하기 위해 IP 기준 분당 요청 한도를 두며, 초과 시 `429`와 `Retry-After` 헤더를 반환합니다. 잘못된 경로·JSON은 `400`, 8MB 초과 본문은 `413`, 조회 시간 초과는 `504`로 응답합니다.

| 경로 | 한도(분당) |
| --- | --- |
| `/api/ai/portfolio-summary` | 5 |
| `/api/market/live` · `search` · `news` · `financials` | 각 30 |
| `/api/securities/enrich`, `/api/portfolio/ingest` | 10 |

- 시세(`/api/market/live`)는 서버 캐시(응답 10초 + 공급자 조회 60초)와 공급자별 서킷 브레이커(연속 3회 실패 시 30초 건너뜀), 전면 실패 시 `stale: true` 폴백을 제공합니다.
- 뉴스(`/api/market/news`)는 45초 Fresh / 10분 Stale-While-Revalidate 캐시와 동시 요청 병합, 아카이브 폴백으로 빠른 응답을 유지합니다.
- 모든 시세 공급자가 동시에 실패하면 `server/alerting.mjs`가 운영 이벤트를 기록하며, `ATOMFOLIO_ALERT_WEBHOOK_URL` 설정 시 Slack 호환 웹훅으로 알림을 보냅니다.

</details>

### 인증

<details>
<summary>펼쳐 보기 — Clerk 토큰 흐름, 게스트 승격, 게스트 워크스페이스 정책</summary>

[Clerk](https://clerk.com)의 headless `useSignIn`/`useSignUp` 훅으로 커스텀 이메일 로그인·회원가입 UI(`src/components/auth/AuthPanel.jsx`)를 구현했습니다.

1. 로그인 시 브라우저에 Clerk 세션이 생성되고, `src/lib/clerkAuthBridge.js`가 모든 API 요청에 `Authorization: Bearer <JWT>` 헤더를 첨부합니다.
2. 서버의 `resolveAuthContext`(`server/workspaceAccess.mjs`)가 `@clerk/backend`의 `verifyToken`으로 서명을 검증해 `sub` 클레임을 workspace 소유자 `userId`로 사용합니다.
3. 로그인 전에는 `guest:<uuid>` 워크스페이스로 동작하며, 로그인 시 `/api/workspace/claim-guest`로 게스트 데이터를 로그인 계정 워크스페이스로 안전하게 병합합니다.
4. `CLERK_SECRET_KEY` / `VITE_CLERK_PUBLISHABLE_KEY`가 없으면 자동으로 게스트 전용 모드로 동작합니다.
5. 프로덕션 환경(`VERCEL=1`)에서는 로컬 테스트용 `ATOMFOLIO_TRUSTED_AUTH_HEADERS`가 항상 비활성화되며, UUID 형식이 아닌 게스트 ID와 공유 `anonymous` 버킷 접근을 차단합니다.

</details>

## 데이터 흐름

```mermaid
flowchart TD
  A["CSV 업로드 또는 직접 입력"]
  B["텍스트 읽기\n인코딩/구분자 처리"]
  C["헤더와 값 패턴 분석"]
  D["표준 필드 매핑\n종목명, 티커, 날짜, 매수가, 수량, 수익률"]
  E["종목 정보 보강\n별칭, 자산군, 지역, 분야, 위험"]
  F["화면용 종목 병합\n동일 종목 중복 축약"]
  G["시계열 원본 유지\ntimelineItems"]
  H["저장\nlocalStorage + API 저장소"]
  I["일별 손익 누적\n마지막 저장일 이후 날짜 생성"]
  J["분석 계산\n점수, 히트맵, 비중, 시뮬레이션\n이번 달 변화, 입력 오류 감지"]
  K["원자형 UI와 도구 패널 렌더링"]

  A --> B --> C --> D --> E
  E --> F
  E --> G
  F --> H
  G --> H
  H --> I
  F --> J
  G --> J
  I --> J
  J --> K
```

### 저장 흐름

```mermaid
sequenceDiagram
  participant U as 사용자
  participant UI as React UI
  participant LS as localStorage
  participant API as /api/portfolio
  participant DB as Postgres 또는 JSON store

  U->>UI: CSV 업로드 또는 직접 입력
  UI->>UI: 포트폴리오 항목 생성
  UI->>LS: 즉시 저장
  UI->>API: debounce 후 서버 저장
  API->>DB: workspace 기준 upsert
  DB-->>API: 저장 결과
  API-->>UI: 동기화 완료
  UI->>UI: 마지막 저장 시간과 상태 표시
```

## 파일 구조

<details>
<summary>펼쳐 보기 — 저장소 폴더 구성</summary>

```text
.
├── README.md
├── package.json
├── vite.config.js
├── vercel.json
├── index.html
├── db/
│   └── schema.sql
├── api/
│   ├── _utils/http.js
│   ├── health.js
│   ├── market/
│   │   ├── financials.js
│   │   ├── live.js
│   │   ├── news.js
│   │   └── search.js
│   ├── portfolio/
│   │   ├── [id].js
│   │   ├── imports.js
│   │   ├── index.js
│   │   └── ingest.js
│   ├── securities/enrich.js
│   └── workspace/
│       ├── claim-guest.js
│       └── session.js
├── server/
│   ├── dev.mjs
│   ├── index.mjs
│   ├── apiHandlers.mjs
│   ├── portfolioIngestion.mjs
│   ├── portfolioStore.mjs
│   ├── postgresPortfolioStore.mjs
│   ├── securityEnrichment.mjs
│   ├── workspaceAccess.mjs
│   ├── rateLimit.mjs
│   ├── marketDataCache.mjs
│   ├── alerting.mjs
│   ├── operationalEvents.mjs
│   ├── newsCache.mjs             # SWR 캐시 + 요청 병합
│   ├── newsArchive.mjs           # 뉴스 제공자 실패 시 지난 기사 폴백
│   ├── finnhubNews.mjs
│   ├── secFilings.mjs            # SEC 13F / N-PORT / Form 4
│   ├── dartFilings.mjs           # 금감원 OpenDART 공시·재무
│   ├── guruQuotes.mjs
│   ├── portfolioReview.mjs       # CSV 업로드 검증
│   ├── secretCrypto.mjs
│   ├── productionReadiness.mjs
│   └── marketData/
│       ├── liveQuoteRouter.mjs
│       └── kisProvider.mjs
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   ├── styles.css
│   ├── components/
│   │   ├── atom/                 # 원자 장면 (washTone.js: 손익 색·빛 세기)
│   │   ├── allocation/
│   │   ├── auth/
│   │   ├── cards/                # 히트맵, 포트폴리오 점수 레이더
│   │   ├── command-palette/      # ⌘K 빠른 검색
│   │   ├── panels/               # AtomDetailPanel, DigitalTwinPanel
│   │   └── tool-drawer/          # 요약·비교·유명인·뉴스 패널
│   ├── data/                     # 종목·공시·유명인 메타데이터 스냅샷
│   ├── legal/                    # 이용약관, 개인정보처리방침
│   ├── constants/
│   ├── lib/
│   │   ├── assetKeywords.js      # 자산군·채권·기술주 키워드 분류
│   │   ├── companyFinancials.js
│   │   ├── digitalTwin.js        # 시장 시나리오·충격 테스트·리밸런싱·복리 예상
│   │   ├── guruCompare.js
│   │   ├── guruLive.js
│   │   ├── holdingIssues.js      # 입력 오류 감지·원클릭 수정
│   │   ├── holdingUpdates.js
│   │   ├── liveMarketData.js
│   │   ├── marketNews.js
│   │   ├── monthlyDigest.js      # 이번 달 변화
│   │   ├── portfolioAllocation.js
│   │   ├── portfolioAnalyticsSummary.js
│   │   ├── portfolioHeatmap.js
│   │   ├── portfolioIngestionCore.js
│   │   ├── portfolioScoring.js
│   │   ├── portfolioSync.js
│   │   └── securityKnowledge.js
│   ├── scene/
│   └── utils/
│       ├── currency.js
│       ├── format.js
│       ├── holdings.js
│       ├── math.js
│       ├── portfolioItems.js
│       ├── scene.js
│       ├── storage.js
│       ├── useAtomTransition.js
│       └── useViewportWidth.js
├── samples/
│   ├── demo/                     # 시연용 포트폴리오 8개 + 입력 오류 예시 1개
│   └── portfolio/                # 파서 회귀 테스트용 CSV
├── scripts/                      # 공시 스냅샷 갱신 및 DB 마이그레이션
├── tests/                        # 단위·통합 테스트 (node --test)
└── docs/
    └── assets/                   # README 스크린샷 에셋
```

</details>

## 주요 개선 및 품질 포인트

| 영역 | 해결한 문제 | 적용 내용 |
| --- | --- | --- |
| 카테고리 필터 탐색 | 상세 카드 `×`를 닫으면 카테고리 연결까지 함께 꺼짐 | 기준 종목(`groupAnchorAtomId`)을 분리해 닫기·스크롤 후에도 연결 유지, 중앙 클릭 또는 필터 재클릭으로만 해제, 하단 연결 상태 배지 추가 |
| 상세 카드 가림 | 상세 카드를 위로 끌면 상단 자산 이름표·`⌘K` 버튼에 가려짐 | `.atom-detail-panel` 레이어 우선순위(`z-index: 90`) 상향 및 스크롤·드래그 이벤트 격리 |
| 시뮬레이션 사용성 | 고정 프리셋 버튼만 있고 시장 시나리오·충격 테스트 결과가 서로 덮어씀 | 투자 성향·월 투자금·투자 기간을 60fps 슬라이더 + 직접 입력으로 개편하고, 시장 시나리오·충격 테스트·리밸런싱 결과를 각 섹션 아래 분리 표시 |
| 채권 충격 정확도 | NASDAQ 상장 채권 ETF(`TLT`, `BND`)가 기술주 급락에 기술주로 오분류됨 | 거래소명 `NASDAQ`과 지수 `NASDAQ-100`을 구분하고 채권 전용 `bondShock` 축 추가 |
| 렌더링 부드러움 | 24~30fps 제한, 포트폴리오 전환 시 루트 리렌더링, 매 프레임 SVG 블러·리플로우 | 60fps 상향, DOM ref 기반 dissolve/materialize, `ResizeObserver` 적용, `startTransition` + GPU 합성 탭 전환 |
| 실시간 뉴스 속도 | 순차 피드 호출과 4.5초 동기 OG 이미지 스크래핑으로 첫 로딩 지연 | 국내·해외 병렬 수집, 900ms 썸네일 마감, 45초 Fresh / 10분 SWR 서버 캐시, 앱 진입 백그라운드 프리페치, 30초 실시간 갱신 |
| 시세·환율 일관성 | 시세 실패 시 기존 현재가 유실, 기본 환율과 실시간 환율 혼용 | 성공 종목만 부분 갱신, 마지막 환율 저장·공유, 30초 중복 조회 방지 |
| 라벨 가독성 | 긴 영문 ETF 이름이 원자 하단에서 서로 겹침 | 스테이지 라벨의 반복 접미사(`Index Fund ETF Shares` 등) 축약 및 재배치 |

## 구현하면서 어려웠던 부분

### CSV가 일정하지 않았다
실제 증권사 CSV는 종목명, 계좌명, 날짜, 평가금액, 수익률의 컬럼명과 순서가 제각각입니다. 헤더명만 보는 방식에서 값 패턴까지 함께 추론하는 구조로 바꿔 다양한 파일을 그대로 수용할 수 있게 했습니다.

### 종목명과 메타데이터를 구분하기 어려웠다
`미국`, `기술`, `대형주`, `고위험` 같은 메타데이터와 `TIGER 미국S&P500` 같은 실제 종목명을 단순 문자열 필터로 구분하면 오탐이 생깁니다. ETF 브랜드, 한국식 별칭, 티커 패턴을 별도 사전(`securityKnowledge.js`)으로 관리하고, 거래소명(`NASDAQ`)과 기술주 지수(`NASDAQ-100`)를 분리해 정확도를 높였습니다.

### 같은 종목이 날짜별로 여러 줄 반복됐다
거래 내역이나 날짜별 평가 데이터는 같은 종목이 수십 행으로 반복됩니다. 그대로 전자로 그리면 화면이 깨지므로, 화면 표시용 최신 보유 목록과 날짜별 시계열 원본(`timelineItems`)을 분리해 관리했습니다.

### 저장과 시계열 누적을 함께 맞춰야 했다
포트폴리오를 마지막으로 저장한 뒤 하루 이상 지나면 빈 날짜가 생기지 않도록 마지막 저장일부터 오늘 사이의 날짜별 스냅샷을 계산하되, 이미 존재하는 날짜·종목 기록은 중복 생성하지 않도록 설계했습니다.

### 애니메이션 부드러움과 React 상태 업데이트 분리
3D 원자 회전, 포트폴리오 전환, 도구 서랍 전환이 한 화면에서 동시에 일어나기 때문에 매 프레임 React 최상위 상태를 바꾸면 버벅임이 생깁니다. 애니메이션 상태는 ref와 `useSyncExternalStore`로 격리하고, 전환 스케일은 DOM 스타일에 직접 반영해 60fps를 유지했습니다.

### 로컬 환경과 서버리스 배포 환경의 차이
로컬에서는 파일 기반 JSON 저장소로 바로 실행할 수 있어야 하고, Vercel 배포에서는 서버리스 함수와 Postgres가 필요합니다. `portfolioStore`를 추상화해 `DATABASE_URL` 유무에 따라 Postgres와 JSON 저장소로 자동 전환되도록 나눴습니다.

## 실행 방법

### 요구 환경

- Node.js 20 이상
- npm

### 설치

```bash
npm install
```

### 로컬 개발 서버

```bash
npm run dev
```

실행 후 브라우저에서 아래 주소를 엽니다.

```text
http://localhost:5173
```

`.env.local`이 `vercel env pull`로 받은 파일이면 운영 DB 대신 로컬 `data/portfolio-store.json`을 사용합니다. 의도적으로 원격 DB에 연결하려면 `ATOMFOLIO_DEV_USE_REMOTE_DB=true npm run dev`로 실행합니다.

`localhost`는 개발용 주소이며, 실제 배포 사이트는 [https://atomfolio.vercel.app](https://atomfolio.vercel.app)입니다.

### 빌드 및 프로덕션 미리보기

```bash
npm run build
npm run preview
```

## 환경 변수와 배포

Postgres 저장소를 사용하려면 환경 변수에 아래 값을 설정합니다. (`DATABASE_URL`이 없으면 로컬 JSON 저장소로 동작)

```bash
DATABASE_URL="postgres://user:password@host.neon.tech/neondb?sslmode=require"
ATOMFOLIO_STORE_DRIVER="postgres"
ATOMFOLIO_DB_AUTO_MIGRATE="true"
```

로그인은 Clerk로 처리합니다. 미설정 시 `guest:<uuid>` 게스트 전용 모드로 동작합니다.

```bash
CLERK_SECRET_KEY="sk_test_..."
VITE_CLERK_PUBLISHABLE_KEY="pk_test_..."
```

로컬 개발에서 Clerk 없이 인증을 시뮬레이션할 때만 아래 플래그를 사용할 수 있으며(`VERCEL=1` 프로덕션에서는 항상 비활성화):

```bash
ATOMFOLIO_TRUSTED_AUTH_HEADERS="true"
```

유명인 탭(SEC·DART 공시)의 실시간 조회에는 아래 서버 환경 변수가 필요합니다(미설정 시 번들 스냅샷으로 동작).

```bash
SEC_CONTACT_EMAIL="contact@example.com"   # sec.gov User-Agent 연락처
DART_API_KEY="..."                        # https://opendart.fss.or.kr 무료 발급
```

**Vercel Hobby 플랜 함수 제한(12개)**: `api/` 아래 엔드포인트 개수를 12개 이하로 유지하기 위해 `/api/gurus/{search,profile,quotes}`는 `api/market/search.js`가 `route` 쿼리로 분기 처리하고 [vercel.json](vercel.json)의 rewrite로 경로를 유지합니다.

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "functions": { "api/market/search.js": { "maxDuration": 60 } },
  "rewrites": [
    { "source": "/api/gurus/search", "destination": "/api/market/search?route=gurus-search" },
    { "source": "/api/gurus/profile", "destination": "/api/market/search?route=gurus-profile" },
    { "source": "/api/gurus/quotes", "destination": "/api/market/search?route=gurus-quotes" },
    {
      "source": "/((?!api/).*)",
      "destination": "/index.html"
    }
  ]
}
```

## API 요약

| API | 역할 |
| --- | --- |
| `GET /api/health` | 서버·저장소 상태 및 프로덕션 준비도(`readiness`) 확인 |
| `GET /api/market/live` | 현재가, 변동률, 차트 데이터 조회 |
| `GET /api/market/search` | 종목 후보 검색 |
| `GET /api/market/news` | 실시간 시장 뉴스 조회 (SWR 캐시 + 아카이브 폴백) |
| `GET /api/market/financials` | 미국 SEC / 국내 DART 기업 재무 정보 조회 |
| `GET /api/gurus/search?q=` | 유명인·기관·국내 상장사(DART) 검색 |
| `GET /api/gurus/profile?cik=\|etf=\|buzz=\|dart=` | SEC 13F·Form 4, 펀드 N-PORT, 레딧 언급, DART 지분 조회 |
| `GET /api/gurus/quotes?symbols=` | 유명인 화면 보유 종목 시세·변동률 |
| `GET /api/workspace/session` | 현재 로그인 상태와 workspace 확인 |
| `POST /api/workspace/claim-guest` | 로그인 사용자 workspace로 게스트 데이터 병합 |
| `POST /api/portfolio/ingest` | CSV 텍스트를 표준 포트폴리오로 변환 |
| `GET /api/portfolio` | 저장된 포트폴리오 목록 |
| `POST /api/portfolio` | 포트폴리오 저장 |
| `PUT /api/portfolio/:id` | 포트폴리오 수정 |
| `DELETE /api/portfolio/:id` | 포트폴리오 삭제 |
| `GET /api/portfolio/imports` | 업로드 이력 조회 |
| `POST /api/securities/enrich` | 종목 메타데이터 보강 |

## 검증

- `npm test` (`node --test`): **241개 중 240개 통과** (1개는 외부 DB 미설정 시 건너뜀 — CSV 파서, 점수, 이번 달 변화, 입력 오류 감지·수정, 채권/기술주 충격 분류, 시세 병합, 인증 격리, 레이트 리밋, 서버 오류 처리 등)
- `npm run lint`: ESLint 에러·경고 0건
- `npm run build`: Vite 프로덕션 번들 빌드 정상 완료
- `samples/demo/` 예시 CSV 8개 및 `입력 오류 예시.csv` 업로드·원클릭 수정·시뮬레이션·카테고리 필터·실시간 뉴스 동작 검증

## 주의사항

> [!IMPORTANT]
> AtomFolio는 투자 데이터를 정리하고 사용자가 입력한 가정을 계산해 보여주는 참고용 도구입니다. 투자 조언이나 매수/매도 추천 서비스가 아니며 수익을 보장하지 않습니다. 외부 시세와 뉴스는 공개 엔드포인트를 사용하므로 네트워크 상태나 제공자 정책에 따라 응답이 제한될 수 있습니다.
