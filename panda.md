
## 환경 설정
Java - JDK 1.8.0_111
DB - Oracle Database 11g Express Edition 
Server - tomcat 8.0
IDE - eclipse Neon.1a Release (4.6.1)

## 사용 언어 
Java, Oracle SQL, Javascript, html, JSP
예비 사용 언어 - 부트스트랩, JQuery, Ajax

## 개발 기간
16.01.15 ~ 16.02.25일(41일) 약 6주

## 개발 개요 - JSP와 Servlet 을 이용한 MVC2 패턴으로 쇼핑몰을 제작
최소 목표 - 회원 관리 기능, 상품 관리 기능, 구매 기능
추가 목표 - 상품 검색 기능, 실시간 인기 상품 목록,

***

### 주차 별 진행 예상도

*  1주차(1.15 ~ 1.21) - 로그인,회원 가입 및 top,bottom 작성, main page에 상품관리 기능(카테고리, 상품 등록)
*  3주차(1.29 ~ 2.04) - 최소 목표 달성
*  4주차(2.05 ~ 2.11) - 최소 목표 달성 후 추가 목표 실행
*  5주차(2.12 ~ 2.18) - 최소 목표 달성 후 추가 목표 실행
*  6주차(2.19 ~ 2.25) - 마무리 발표

### DB 테이블 설계

*  회원 - Member_no(PK)
*  카테고리 - Category_no(PK)
*  상품 - Goods_no(PK), Category_no(FK1)
*  구매 - buy_no(PK), Member_no(FK), Goods_no(FK)

회원가입 및 로그인> 
*  회원가입 시 생성된 정보를 memberDTO를 통해 디비에 저장
*  meberDTO: ${id},${pw},${name},${point},${age},${email},${phone},${adress} 로 구성
*  로그인 시 디비에 저장된 정보를 memberDTO에 담아 id와 pw일치 체크 및 정규형검사
*  로그인 성공시 session에 id를 담아 main으로 보냄 
*  로그인 실패시 redirect로 main, alert창을 통해 "로그인실패"

카테고리> 오빠 계획대로!