# STOCK AI 3.0 — 국내 주식용

기존 TradingView 임베드 스크립트를 제거하고 TradingView 차트 임베드 iframe을 직접 사용하는 버전입니다.

## GitHub Pages 배포
1. 저장소의 기존 `index.html`, `README.md`를 교체합니다.
2. 두 파일을 저장소 최상위(root)에 올립니다.
3. Settings → Pages → Deploy from a branch → `main` / `/ (root)`로 설정합니다.
4. 배포 후 새로고침하거나 Safari에서 직접 엽니다.

## 차트 표시 관련
- 코스피 지수 및 종목별 TradingView iframe을 직접 로드합니다.
- 내장 브라우저에서 임베드가 차단되거나 응답하지 않으면 차트 영역에 별도 열기 링크가 나타납니다.
- 종목별 차트 별도 열기 링크도 헤더에 제공합니다.
- TradingView의 외부 임베드 허용 여부, 네트워크 및 브라우저 정책에 따라 앱 내부 표시가 제한될 수 있습니다.

## 참고
뉴스 RSS 수집 및 종목 검색, 관심 종목 저장 기능은 이전 버전 기능을 유지합니다. 외부 데이터는 제공자 정책 및 지연에 영향을 받습니다.
