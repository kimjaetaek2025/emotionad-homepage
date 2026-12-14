# 쇼핑몰 → 회사소개 홈페이지 연결 작업 (배포 요청)

- 요청: 김재택 대표 / 작업·배포: 김진화 과장
- 대상 쇼핑몰: **이모션애드(emotionad.com, emotionad.war)**, **비투비프린트몰(b2bprintmall.com, b2b.war)** — 두 곳 같은 위치·같은 코드
- 연결 주소: **https://company.emotionad.com** (모든 링크 새 창)

## 넣을 위치

| 번호 | 위치 | 내용 | 우선순위 |
|---|---|---|---|
| ③ | 메인 큰 배너 바로 아래, BEST PRODUCTS 제목 위 | 띠배너 이미지 (PC 1200×110 / 모바일 360×100 표시) | 1순위 |
| ② | 헤더 오른쪽 '· 인쇄가이드 · 고객센터 · 견적문의' 맨 앞 | 글자 링크 '· 회사소개' | 2순위 |
| ④ | 하단 푸터의 '페라솔루션(www.pera.co.kr)' 링크 | '회사소개'로 교체 (pera.co.kr 은 지금 403) | 필수 |
| ① | 상단 유틸바 '내 웹하드' 옆 | '회사소개 ›' 버튼 | 선택(②와 중복) |

※ 오른쪽 위는 카카오톡 문의 팝업 자리라 떠 있는 버튼은 넣지 않습니다.

## 파일

- `emotionad_company_banner_pc@2x.png` — 2400×220 (화면 1200×110)
- `emotionad_company_banner_mobile@2x.png` — 720×200 (화면 360×100)
- `company_link_snippets.html` — 위 4곳에 붙여 넣을 코드 (이미지 경로 `/img/banner/` 는 실제 폴더에 맞게 수정)

## 배포 순서

1. 테스트(개발) 서버에 먼저 반영 → 대표 확인
2. https://company.emotionad.com 이 열리는지 확인 (가비아 DNS 연결 후)
3. 운영 반영 (emotionad.war, b2b.war)
4. 반영 후 이 저장소에 이슈/카톡으로 완료 알림