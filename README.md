# 🌍 Global Market Cap & Macro Infographic (`stockinfo`)

전 세계 상장 기업 시가총액 Top 50부터 한·미 섹터별 시가총액, 핵심 거시경제 지표까지 한눈에 비교할 수 있는 실시간 금융 인포그래픽 웹 애플리케이션입니다.

🔗 **Live Demo**: [https://codesamchon.github.io/stockinfo/](https://codesamchon.github.io/stockinfo/)

## ✨ 주요 메뉴 및 기능

* **글로벌 Top 50 (`index.html`)**: 미국 및 글로벌 상장사 상위 50개 기업의 D3.js 비대칭 포스터 트리맵, 국가별 필터, 원화 환산 추정치 및 상세 순위표
* **S&P 500 / KOSPI 200 섹터 (`sp500.html`, `kospi200.html`)**: 섹터별 합산 시가총액·비중 막대그래프(크기 보정 / 실제 비례 전환) 및 섹터 내 Top 3 대표 기업 브리핑
* **한·미 핵심 거시지표 (`macro.html`)**: 기준금리·국채(2Y/10Y)·물가(CPI/PPI)·고용·실질 GDP 비교 대시보드와 주요 주가지수(S&P 500, NASDAQ, SOX, KOSPI, KOSDAQ, VIX) 및 원자재·비트코인 6개월 추이 차트
* **경제 이야기 (`insights.html`)**: GitHub Issues와 연동되는 읽기 전용 시장 인사이트 카드 아카이브 (API 호출 한도 방어용 정적 JSON 백업 포함)
* **편의 기능**: 전 페이지 상단 실시간 지수·환율 티커 바, 라이트/다크 모드 지원

## 🔄 데이터 자동 동기화 구조

별도의 사용자 API 키 입력 없이 GitHub Actions 배치 스크립트가 최신 데이터를 수집하여 정적 JSON으로 배포합니다.

* **`update_market_data.py` → `data/live_market.json`**
  * **글로벌 & 미국 증시**: CompaniesMarketCap 실시간 상장사 랭킹 및 Yahoo Finance (`yfinance`)
  * **한국 증시 & 지수**: 네이버페이 증권 실시간 API (KOSPI, KOSDAQ, 국내 상장사 장중 시총·등락률)
  * **환율 & 거시지표**: Open Exchange Rates (`USD/KRW`), 미국 연준 FRED 공개 CSV, 한국은행 ECOS Open API (`BOK_ECOS_API_KEY`)
* **`sync_insights.py` → `data/insights.json`**
  * 저장소 소유자가 작성한 Open 상태의 GitHub Issues를 파싱해 인사이트 카드 정적 백업 생성

## 🚀 로컬 실행 및 수동 데이터 갱신

```bash
# 1. 저장소 클론
git clone [https://github.com/codesamchon/stockinfo.git](https://github.com/codesamchon/stockinfo.git)
cd stockinfo

# 2. (선택) 최신 시장 데이터 수동 갱신
pip install -r requirements.txt
export BOK_ECOS_API_KEY="your_ecos_api_key" # 선택 사항 (미설정 시 기본 한국 거시지표 유지)
python update_market_data.py

# 3. 로컬 웹 서버 실행
python -m http.server 8000
