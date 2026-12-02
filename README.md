# 서울온 — 카카오 지도 기반 서울 여행 최적화

## 실행
- 압축을 풀고 해당 폴더에서 터미널을 연다.
- `python -m http.server 8000` (Windows에서 python 명령이 없다면 `py -m http.server 8000`)
- 브라우저에서 `http://localhost:8000` 열기.
- API 키 없이 데모 검색/후보 변경/최적화 가능. 데모 좌표와 합성 거리·시간은 실제 검색 또는 도로 데이터가 아니다.

## 카카오 자동 연결 (선택)
1. https://developers.kakao.com/ 에 로그인해 앱 생성.
2. 앱의 카카오맵 제품 사용 설정을 활성화하고, 앱 > 플랫폼 키 > JavaScript 키 상세 설정에서 JavaScript SDK 도메인에 `http://localhost:8000` 등록. 배포 시 배포 사이트의 origin도 등록.
3. `app.js` 상단의 `const KAKAO_JS_KEY = '';` 따옴표 안에 JavaScript 키를 입력한다. 페이지 접속 시 자동 연결되며 사용자에게 키 입력창은 표시하지 않는다. REST API 키, Admin 키 또는 비밀 키를 넣지 않는다. JavaScript 키는 공개된 소스와 브라우저에서 확인할 수 있으므로 허용 도메인 제한 필수. 키가 비어 있거나 연결 실패 시 저장된 예시 장소만 검색할 수 있다.
4. 원하는 장소 검색, + 추가 또는 출발 버튼, 선호도/입장료/체류시간 수정, 경로 계산. 새 카카오 검색 장소는 기본 선호도 5, 입장료 0원, 체류 60분을 임시값으로 사용하며 반드시 수정/확인할 것. 한강 후보는 분류를 직접 한강으로 지정.

## GitHub Pages 배포
- 저장소 루트에 이 폴더 내부의 파일들을 올린다 (`index.html`이 루트에 위치).
- Settings > Pages > Deploy from a branch > main / (root) > Save.
- 실제 장소 검색을 사용하려면 배포 origin (예: https://아이디.github.io)을 카카오 JavaScript SDK 도메인에 등록한다.

## 데이터 및 알고리즘
- Kakao Maps JavaScript SDK + services.Places.keywordSearch: 지도 및 장소 검색, 결과 마커, 페이지 이동.
- OSRM Table API: 추가한 장소 및 출발지로부터 거리/시간 인접 행렬 요청. OSRM Route API: 최적 방문 순서를 실제 도로 선으로 표시. 경로 선 실패 시 점선으로 방문 순서만 표시. 이동시간은 실시간 교통 정보가 아니다. OSRM 계산 실패 시 가상 거리·시간으로 자동 전환하지 않음.
- 기존 algorithms.js 유지: 배열, Map, Set, 가중치 방향 그래프, 병합 정렬, 그리디, 0/1 배낭 DP 완화, 백트래킹+분기한정. DP는 비용과 시간의 낙관적 하한으로 상한 계산, 실제 가능 경로는 그리디/백트래킹 검증. 탐색 50만 노드 한도 도달 시 최적 보장 없음.
- 기존 예산 10만원/식비 3만원/식사 60분/한강 최대 1곳/출발지 복귀 옵션 유지. 입장료 및 택시비 추정, 운영시간/혼잡/식당 경로 미반영.
- 후보 20개 제한. 동적 인덱스 재할당, 동일 ID 또는 거의 같은 좌표 중복 방지. 같은 위치의 다른 시설을 독립 방문지로 추가하지 못할 수 있음.
- 실제 지도 SDK 및 OSRM 외부 응답은 이번 수정에서 확인하지 못함. 키 없이 사용할 수 있는 데모 UI 및 알고리즘은 별도로 확인함.

## 파일
- index.html: 레이아웃과 UI 스타일
- app.js: 장소 검색, 후보 상태, 지도 및 계산 연결
- algorithms.js: 기존 핵심 알고리즘
- api.js: OSRM Table API
- data.js: 키 없는 데모용 예시 장소
- test.js: 알고리즘 및 동적 후보 테스트 (`node test.js`)

공식 문서: https://apis.map.kakao.com/web/guide/ / https://project-osrm.org/docs/v26.6.1/http
