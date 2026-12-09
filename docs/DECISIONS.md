# VITUNE — Product Decisions

이 문서는 프로젝트의 확정된 방향과 이후 변경 이력을 기록합니다.

## Confirmed decisions

| Area | Decision |
|---|---|
| Brand | VITUNE |
| Brand meaning | Vitamin + Fortune |
| Language | 한국어 중심 |
| Platform | Mobile-first Web |
| Design direction | Paper Editorial Minimalism |
| Core experience | 하루 한 번 랜덤 영양제 뽑기와 운세 확인 |
| Initial content | 비타민 C, 비타민 B, 비타민 D, 오메가3, 마그네슘, 아연 |
| Persistence | MVP에서는 localStorage |
| Backend | MVP 범위에서 제외 |
| Sharing | 결과 카드 PNG 저장 및 모바일 공유 |

## Design constraints

- 중성 회색, 흰색, 검정 중심의 무채색 팔레트
- 얇은 테두리와 정돈된 인쇄물 레이아웃
- Pretendard 및 Inter 중심의 타이포그래피
- 과한 그림자, 그라데이션, 광택, 판타지풍 장식 배제
- 병원 진료카드와 처방전의 정보 구조에서 영감

## Product constraints

- 서비스는 엔터테인먼트 목적입니다.
- 결과를 건강 진단이나 복용 권고로 표현하지 않습니다.
- MVP는 비회원 사용을 기본으로 합니다.
- 브라우저 로컬 저장소 기반이므로 기기 간 결과 동기화는 보장하지 않습니다.

## Open questions

다음 항목은 구현 전 또는 프로토타입 검증 과정에서 확정합니다.

1. 영양제 6종의 실제 결과 문구와 키워드 세트
2. 운세 등급 체계 사용 여부
3. 날짜별 결과를 결정하는 랜덤 알고리즘과 재현성 정책
4. 결과 카드의 최종 비율 및 공유 문구
5. 출시 후 분석 도구 도입 여부

## Change log

- v1.0: 브랜드, 언어, 플랫폼, 핵심 경험 및 디자인 방향 최초 확정
