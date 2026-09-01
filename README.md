# 김동현 (Kim Donghyun)

백엔드 개발자를 목표로 공부하고 있습니다.

기능을 구현하는 것에 그치지 않고, **왜 그렇게 동작하는지 이해하고 문제의 원인을 분석하는 과정**을 중요하게 생각합니다.
프로젝트를 진행하며 인증 및 보안, 데이터 정합성, 동시성, 배포 및 운영 환경까지 직접 경험하며 백엔드 개발 역량을 쌓고 있습니다.

---

## Education

* 건국대학교 컴퓨터공학부 (2022.03 ~ )
* 교내 IT 개발 동아리 KUIT 7기 Server 부원

---

## Tech Stack

### Language

* `Java`
* `C/C++`

### Backend

* `Spring Boot`
* `Spring Data JPA`

### Database

* `MySQL`
* `Flyway`

### Infrastructure & DevOps

* `AWS EC2`
* `Docker`
* `Nginx`
* `Linux (Ubuntu)`
* `GitHub Actions`

### Tools

* `Git`
* `GitHub`
* `Notion`

---

## Project

### Gather

> 대학생을 위한 봉사활동 탐색 및 모집 서비스

**Backend Developer · Auth / User / Infrastructure**

#### Authentication & Security

* 이메일 및 카카오 회원가입 및 로그인 구현
* JWT 기반 Access Token / Refresh Token 인증 구조 구현
* Refresh Token Rotation을 적용한 토큰 재발급 구조 구현
* 이메일, 휴대폰 인증 및 계정 복구 기능 구현
* 이메일 OTP의 HMAC-SHA256 저장을 통한 인증정보 보호
* 회원 탈퇴 및 카카오 계정 연결 해제 처리

#### Data Integrity

* 트랜잭션과 비관적 잠금을 활용한 인증 정보의 일회성 소비 보장
* 로그인·비밀번호 재설정, 회원 탈퇴 등 경쟁 상황의 동시성 처리
* 실제 MySQL 환경에서 동시성 및 Flyway Migration 검증
* 인증 및 탈퇴 관련 개인정보의 보유기간 관리와 자동 파기 처리

#### Infrastructure & DevOps

* AWS EC2 + Nginx 기반 Spring Boot 운영 환경 구성 및 관리
* Docker 기반 MySQL 운영
* Nginx TLS termination을 통한 HTTPS 구성
* GitHub Actions 기반 CI/CD 파이프라인 운영 및 개선
* 배포 전 환경변수 검증, Health Check 및 장애 대응 절차 구축
* 운영 환경의 로그, CORS, 보안 설정 관리

#### Tech Stack

`Java` `Spring Boot` `Spring Security` `Spring Data JPA` `MySQL` `Flyway`
`AWS EC2` `Docker` `Nginx` `GitHub Actions`

🔗 **Repository:** [KUIT-GATHER/gather-back](https://github.com/KUIT-GATHER/gather-back)

---

## Contact

* Email: [newdhkim0615@gmail.com](mailto:newdhkim0615@gmail.com)
* GitHub: [github.com/newdhkim](https://github.com/newdhkim)
