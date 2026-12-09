# AtomFolio

포트폴리오 보유 종목을 **3D 원자 궤도**로 시각화하고, 수익률·위험도·리밸런싱·충격 테스트·유명 투자자 비교·실시간 시장 뉴스를 한 화면에서 탐색할 수 있는 오픈소스 웹 포트폴리오 분석 서비스입니다.

<p align="center">
  <img src="docs/assets/atomfolio-current-atomview.jpg" alt="AtomFolio 3D 원자 포트폴리오 화면" width="100%" />
</p>

---

## 주요 기능

### 1. 3D 인터랙티브 원자 포트폴리오
- **직관적인 시각화**: 보유 종목이 중심 원자핵을 공전하는 전자로 배치됩니다. 전자 크기는 보유 비중/수량을, 후광 색상은 수익(+)·손실(-) 강도를 나타냅니다.
- **부드러운 60fps 회전 & 관성 글라이드**: 마우스·터치 드래그로 원자를 자유롭게 회전시키고 관성으로 감속합니다.
- **카테고리 필터 연결 탐색**: `투자 지역`, `분야`, `투자 스타일`, `위험 등급` 필터를 켜고 종목을 선택하면 같은 그룹 종목들이 하이라이트됩니다. 종목 상세 카드를 `×`로 닫아도 연결 상태가 유지되며, 원자 중앙 클릭 또는 필터 버튼 재클릭으로 해제할 수 있습니다.
- **드래그 가능한 종목 상세 카드**: 평가금액, 비중, 보유수량, 매수가→현재가 트랙, 전체 항목을 한눈에 확인하고 카드 위치를 자유롭게 이동할 수 있습니다.
- **중앙 클릭 시세 새로고침**: 선택·필터가 없는 상태에서 원자핵을 누르면 중심에서 빛 파동이 퍼지며 최신 시세를 갱신합니다.

### 2. 포트폴리오 요약 · 점수 · 날짜별 손익
- 평가금액, 누적 손익, 수익률, 상위 종목 집중도, 실질 분산 종목 수, 리밸런싱 제안을 한 화면에 정리합니다.
- **6축 포트폴리오 점수**(수익성·분산투자·위험관리·포트폴리오 구성·매수 시점 분산·수익 안정성)를 균형형·성장형·안정형·공격형 가중치로 비교할 수 있습니다.
- 일별 스냅샷 기반 **날짜별 손익률 히트맵**으로 흐름을 추적합니다.

<p align="center">
  <img src="docs/assets/atomfolio-current-summary.jpg" alt="AtomFolio 요약 및 점수 분석" width="49%" />
  <img src="docs/assets/atomfolio-current-simulation.jpg" alt="AtomFolio 투자 시뮬레이션" width="49%" />
</p>

### 3. 투자 시뮬레이션 & 고급 실험
- **빠른 복리 예상**: `투자 성향(예상 연 수익률)`, `월 투자금`, `투자 기간`을 부드러운 슬라이더와 직접 입력으로 동시에 조절해 예상 최종 금액·총 납입금·누적 수익률을 실시간 확인합니다.
- **고급 실험 (결과 분리 표시)**:
  - **시장 시나리오**: 전체 시장·미국 자산·기술주·금/현금·채권·리츠 등 자산군별 충격을 직접 설정해 포트폴리오 영향을 계산합니다.
  - **충격 테스트**: `기술주 급락`, `금리 상승`, `환율 급등`, `글로벌 경기침체`, `방어장세` 프리셋을 원클릭으로 시뮬레이션하며, 시장 시나리오 결과와 따로 나란히 비교할 수 있습니다.
  - **리밸런싱 실험**: 목표 비중을 입력해 자산군별 매수·매도 필요 금액과 위험 점수 변화를 확인합니다.

### 4. 유명 투자자 포트폴리오 비교
- SEC 13F 공시 기반 글로벌 투자자(워런 버핏 등), 국민연금, 국내 상장사 주요 주주(DART) 포트폴리오를 동일한 3D 원자로 탐색합니다.
- **내 포트폴리오와 비교하기**를 누르면 두 원자가 나란히 배치되고 공통 보유 종목이 빛의 선으로 연결됩니다.

<p align="center">
  <img src="docs/assets/atomfolio-famous-investor.jpg" alt="유명 투자자 포트폴리오" width="49%" />
  <img src="docs/assets/atomfolio-famous-compare.jpg" alt="내 포트폴리오와 비교" width="49%" />
</p>

### 5. 실시간 시장 뉴스 & 빠른 검색 (`⌘K`)
- 국내·해외 증시 뉴스를 병렬 수집·캐싱(Stale-While-Revalidate) 및 백그라운드 프리페치로 빠르게 불러오고, 30초 주기로 실시간 갱신합니다.
- `⌘K` / `Ctrl+K` 커맨드 팔레트로 보유 종목 이동, 삭제, 계좌 간 이동, 탭 전환을 키보드만으로 처리합니다.

<p align="center">
  <img src="docs/assets/atomfolio-current-news.jpg" alt="실시간 시장 뉴스" width="49%" />
  <img src="docs/assets/atomfolio-current-commandpalette.jpg" alt="빠른 검색 커맨드 팔레트" width="49%" />
</p>

---

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| 프론트엔드 | React 18, Vite 5, Three.js, SVG 3D Projection |
| 백엔드 / API | Node.js HTTP Server / Vercel Serverless Functions |
| 인증 · 저장소 | Clerk Auth (선택), Neon Postgres (선택) / 로컬 JSON 저장소 |
| 외부 금융 데이터 | Yahoo Finance, SEC EDGAR (13F), OpenDART, Naver Finance / Bing News RSS |
| 테스트 · 품질 | Node built-in test runner (`node --test`), ESLint, Prettier |

---

## 빠른 시작

### 요구 사항
- Node.js 20 이상

### 설치 및 실행
```bash
npm install
npm run dev
```
- 개발 서버 실행 후 브라우저에서 `http://localhost:5173` 으로 접속합니다.
- 환경 변수 없이도 게스트 모드로 모든 핵심 기능과 예시 포트폴리오(`samples/demo/`)를 바로 체험할 수 있습니다.
- 선택 연동(Clerk 로그인, Neon Postgres, DART, Finnhub 등)은 `.env.example`을 참고해 `.env.local`에 설정합니다.

### 주요 스크립트
```bash
npm run dev       # 프론트엔드(Vite) + 백엔드 API 서버 동시 실행
npm run build     # 프로덕션 번들 빌드 (dist/)
npm run preview   # 빌드 결과물 정적 서빙 + API 서버 실행
npm test          # 단위 테스트 실행 (node --test)
npm run lint      # ESLint 검사
```

---

## 프로젝트 구조

```text
├── api/                  # Vercel 서버리스 API 엔트리포인트
├── db/                   # Postgres 스키마 및 마이그레이션
├── docs/assets/          # README 스크린샷 에셋
├── public/               # 정적 파일 (파비콘, 투자자 이미지 등)
├── samples/              # 데모 및 테스트용 포트폴리오 CSV 샘플
├── scripts/              # 데이터 수집 및 DB 마이그레이션 스크립트
├── server/               # API 핸들러, 시세/뉴스 캐시, 저장소, 외부 금융 API 연동
├── src/
│   ├── components/       # 원자 뷰, 상세 카드, 도구 서랍, 시뮬레이션, 뉴스, 유명인 비교 UI
│   ├── constants/        # 씬 및 다국어 UI 상수
│   ├── data/             # 종목·투자자 메타데이터 스냅샷
│   ├── lib/              # 포트폴리오 분석, 점수, 히트맵, 시뮬레이션, 뉴스·시세 클라이언트
│   ├── scene/            # 3D 씬 유틸리티
│   └── utils/            # 통화, 포맷, 수학, 3D 투영, 상태 전환 훅
└── tests/                # 단위 및 통합 테스트
```

---

## 안내

AtomFolio에서 제공하는 수익률, 위험 점수, 투자 시뮬레이션 및 외부 공시·뉴스 정보는 참고용 분석 도구이며 투자 권유나 수익 보장을 의미하지 않습니다.
