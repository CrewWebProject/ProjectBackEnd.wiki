### BackEnd의 협업 Convention 입니다.
---
#### 1. Git Convention 

> 새로운 기능 구현
> * Feature: ~~기능 구현

> 빌드 관련 수정
> * Fix: 빌드 관련 ~파일 수정

> 스타일 수정
> * Style: ~~ 스타일 코드 수정

> 리팩토링
> * Refactor: ~~리팩토링

> 테스트 코드 수정
> * Test: ~~테스트 코드 수정

> 버그 수정
> * bugfix: ~~버그 수정

> 그 외 자잘한 수정
> * chore: ~~수정

---

#### 2. Production Process

> develop
> * develop : 개발 작업 환경 ( 모두가 협업해서 개발을 진행하는 작업 환경 )

> staging
> * staging : 실제 운영되는 서버와 동일 사양을 가짐 ( dev 1차 테스트가 무사히 완료되면 배포 후 재테스트 )

> production
> * production : 실제 회원들에게 운영되는 서버 작업 환경 ( 배포 일정 잡은 후 배포 )

---
#### 3. Model Convention
##### ex) performance
> performance
> * 데이터의 최상위 정보를 담고있는 Table 

> performance_detail
> * 데이터의 한 depth 더 깊은 상세 데이터를 담고있는 Table

> performance_meta
> * 데이터의 컨텐츠 정보 (미디어 정보)를 담고있는 Table