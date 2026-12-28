# 게시판·회원·관리자 REST API (Spring Boot)
 
라이징캠프에서 개인 과제로 만든 백엔드 프로젝트입니다. Java와 Spring을 처음 배우며 구현했고, Gridge 테스트를 최종 통과했습니다.
 
- **기간:** 2025.07 ~ 2025.11 교육 과정 중 진행
- **인원:** 1명 (개인 프로젝트)
 
## 기술 스택
 
| 구분 | 사용 기술 |
|---|---|
| Backend | Java 17, Spring Boot 3.5, Spring Security, JPA, QueryDSL |
| Database | MySQL |
| 인증 | JWT, 카카오 OAuth2 |
| 문서·테스트 | Swagger, Postman |
| 배포 | Docker, GitHub Actions, Docker Hub |
 
## 주요 기능
 
| 구분 | 기능 | API |
|---|---|---|
| 회원 | 회원가입, 로그인 | `POST /api/auth/signup`, `POST /api/auth/login` |
| 회원 | 비밀번호 변경, 개인정보 재동의 | `PATCH /api/users/resetpassword`, `PATCH /api/users/reagree` |
| 게시글 | 작성, 목록 조회, 신고 | `POST /api/posts`, `GET /api/posts`, `POST /api/posts/{postId}/report` |
| 관리자 | 회원 관리 | `/api/admin/user` |
| 관리자 | 게시글 조회, 상태 변경, 삭제 | `/api/admin/post` |
| 관리자 | 신고 및 로그 조회 | `/api/admin/report`, `/api/admin/log` |
 
## 구조
 
요청은 `Controller → Service → Repository → MySQL` 순서로 처리됩니다.
 
- **Controller:** 요청을 받고 응답을 돌려줌
- **Service:** 실제 처리 규칙 담당
- **Repository:** DB 조회와 저장 담당
 
## ERD
 
<img width="1875" height="932" alt="ERD" src="https://github.com/user-attachments/assets/8c9a7ed0-ad3c-4f4b-890c-4e959715769f" />
 
