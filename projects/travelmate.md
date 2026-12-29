# TravelMate · 여행 관리 서비스

여행별로 일정과 지출, 첨부 문서를 관리하고 목적지 날씨와 국가별 가이드를 조회하는 개인 학습용 프로젝트입니다.

| 구분 | 내용 |
| --- | --- |
| 기간 | 2026.06 |
| 제작 방식 | Antigravity로 프론트엔드·백엔드 코드와 DB 설계 전체 생성 |
| 실행 환경 | 로컬 개발용 · 서버 미배포 |
| 사용 기술 | Java · Spring Boot · Spring Data JPA · H2 · React 18 · Vite |

[소스 코드 보기](https://github.com/Leeda2/practice/tree/master/Travel%20Mate)

## 데이터 조회 방식

- **날씨** — OpenMeteoWeatherService가 Open-Meteo의 위치 검색과 날씨 API를 사용합니다.
- **국가별 가이드** — AIController가 국가명으로 H2에 저장된 가이드를 먼저 찾습니다. 저장된 값이 없으면 코드에 미리 작성된 가이드를 `getPrebuiltGuide()`로 가져와 저장하고 반환합니다. 이후 같은 국가를 조회하면 저장된 내용을 사용합니다.

## 데이터 구조

여행 정보인 `Trip`에는 사용자 식별자 `userId`가 있습니다. 일정(`Schedule`), 문서(`Document`), 실제 지출(`ExpenseActual`)은 각각 `tripId`로 소속 여행을 구분합니다. 로컬 데이터는 H2 파일에 저장됩니다.

[포트폴리오로 돌아가기](../README.md)
