# Copi — 소개팅 웹사이트

![Java](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.4-6DB33F?logo=springboot&logoColor=white)
![MyBatis](https://img.shields.io/badge/MyBatis-3.0.3-000000)
![MySQL](https://img.shields.io/badge/DB-MySQL-4479A1?logo=mysql&logoColor=white)
![JSP](https://img.shields.io/badge/View-JSP%20%2B%20JSTL-FF6F00)
![WebSocket](https://img.shields.io/badge/WebSocket-STOMP%20%2F%20SockJS-010101)

회원가입부터 프로필 탐색, 하트(좋아요)와 랭킹, 커뮤니티 게시판, 1:1 쪽지와 실시간 채팅,
선물하기와 포인트 충전까지 한 흐름으로 이어지는 소개팅 웹사이트입니다.
코리아IT아카데미 과정에서 진행한 프로젝트로, 2024-12-24 발표 자료(21장)가 저장소에 함께 들어 있습니다.

- **주제**: 소개팅 웹사이트 (Project_Copi)
- **발표**: 2024-12-24
- **구성**: Spring Boot + JSP 서버 렌더링 화면, MyBatis/MySQL, STOMP 실시간 채팅, 토스페이먼츠 테스트 결제, 카카오맵

---

## 목차

1. [주요 기능](#주요-기능)
2. [화면 목록](#화면-목록)
3. [기술 스택](#기술-스택)
4. [프로젝트 구조](#프로젝트-구조)
5. [데이터베이스](#데이터베이스)
6. [실행 방법](#실행-방법)
7. [구현 메모와 알려진 제한 사항](#구현-메모와-알려진-제한-사항)
8. [발표 자료](#발표-자료)

---

## 주요 기능

### 회원
- 회원가입: 아이디·비밀번호·이름·나이·성별(남성/여성)·연락처·지역을 입력받아 가입 (`/usr/member/join`)
- 로그인/로그아웃: `HttpSession`의 `loginedMember` 속성으로 로그인 상태를 유지하고, 로그인이 필요한 화면은 `/usr/home/fail` 안내 페이지로 되돌립니다.
- 마이페이지: 내 정보, 보유 포인트, 받은 하트 수, 등록한 사진을 보여주고 선물함으로 이동 (`/usr/member/myPage`)
- 정보 수정: 이름·나이·지역 변경과 프로필 사진 다중 업로드/개별 삭제 (`/usr/member/modify`, `/usr/member/picDelete`)

### 회원 탐색과 하트
- 회원 목록을 카드 형태로 보여주고 성별(전체·남성·여성)로 필터링 (`/usr/member/list`)
- 회원 상세에서는 조회수를 증가시키고, 이전/다음 회원으로 넘겨 볼 수 있습니다 (`/usr/member/detail`)
- 하트 토글은 AJAX로 처리해 새로고침 없이 하트 수가 갱신됩니다 (`/usr/heart/clickLikePoint`, `/usr/heart/getLikePoint`)
- 랭킹 페이지: 하트를 가장 많이 받은 회원 TOP 3와 조회수 TOP 3를 프로필 사진과 함께 노출 (`/usr/member/rank`)

### 커뮤니티 게시판
- 글 작성 시 이미지 여러 장을 함께 업로드 (`/usr/article/write`)
- 목록에서 썸네일·제목·작성자 표시, 상세에서 조회수 증가 (`/usr/article/list`, `/usr/article/detail`)
- 수정 화면에서 기존 이미지 삭제와 새 이미지 추가를 함께 처리 (`/usr/article/articleModify`)

### 쪽지와 실시간 채팅
- 1:1 쪽지: 받은 쪽지함·보낸 쪽지함·쪽지 상세 (`/usr/message/list`, `/usr/message/send`, `/usr/message/detail`)
- 실시간 채팅: STOMP over SockJS(`/ws-stomp`)로 연결하고 `/pub/messages` 발행 → `/sub/message` 구독 구조로 메시지를 주고받으며, 대화 내용은 `chat` 테이블에 저장됩니다. (`/usr/chat/chat`)
- 읽지 않은 채팅 수를 조회해 알림 배지로 표시 (`/getUnreadChats`)

### 선물하기와 포인트 충전
- 선물 목록/등록: 선물 이름과 가격, 이미지를 등록해 선물 카탈로그 구성 (`/usr/gift/GiftList`, `/usr/gift/upload`)
- 선물 보내기: 잔여 포인트가 선물 가격보다 적으면 차단하고, 성공 시 포인트를 차감한 뒤 `present`·`giftPic`에 기록 (`/usr/gift/doSend`)
- 보낸/받은 선물함과 선물 메시지 상세 (`/usr/gift/list`, `/usr/gift/detail`)
- 포인트 충전: 토스페이먼츠 테스트 결제창 호출 → 성공 콜백에서 결제 승인 API(`/v1/payments/confirm`)를 시크릿 키 Basic 인증으로 호출해 검증한 뒤 포인트 적립 (`/usr/point/point`, `/usr/point/paymentSuccess`)

### 지도로 보는 주변 회원
- 회원의 지역(`areaId`)을 카카오맵 Geocoder로 좌표로 변환해 커스텀 마커로 표시
- 성별에 따라 마커 테두리 색을 구분하고, 마우스를 올리면 이름·나이가 뜨며 마커를 누르면 해당 회원 상세로 이동 (`/usr/member/map`)

---

## 화면 목록

| 구분 | URL | 설명 |
| --- | --- | --- |
| 홈 | `/`, `/usr/home/home` | 메인 화면 |
| 회원 | `/usr/member/join`, `/usr/member/login` | 회원가입, 로그인 |
| 회원 | `/usr/member/myPage`, `/usr/member/modify` | 마이페이지, 정보 수정 |
| 회원 | `/usr/member/list`, `/usr/member/detail` | 회원 목록, 회원 상세 |
| 회원 | `/usr/member/rank`, `/usr/member/map` | 랭킹, 지도 |
| 커뮤니티 | `/usr/article/list`, `/usr/article/write` | 게시글 목록, 작성 |
| 커뮤니티 | `/usr/article/detail`, `/usr/article/articleModify` | 게시글 상세, 수정 |
| 쪽지 | `/usr/message/list`, `/usr/message/send` | 받은 쪽지함, 쪽지 보내기 |
| 채팅 | `/usr/chat/chat?receiverId=` | 실시간 1:1 채팅 |
| 선물 | `/usr/gift/GiftList`, `/usr/gift/send`, `/usr/gift/list` | 선물 목록, 선물 보내기, 선물함 |
| 포인트 | `/usr/point/point`, `/usr/point/paymentSuccess` | 포인트 충전, 결제 성공 처리 |

---

## 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 언어 | Java 17 |
| 프레임워크 | Spring Boot 3.3.4 (WAR 패키징), Spring MVC, Spring WebSocket |
| 뷰 | JSP + JSTL (tomcat-embed-jasper), Tailwind CSS, daisyUI, jQuery, Font Awesome |
| 데이터 | MySQL, MyBatis 3.0.3 (Mapper 인터페이스 + 어노테이션 SQL) |
| 실시간 | STOMP over SockJS (Simple Broker `/sub`, 발행 prefix `/pub`) |
| 외부 연동 | 토스페이먼츠 결제(테스트), 카카오맵 JavaScript SDK |
| 편의 | Lombok, Spring Boot DevTools |

---

## 프로젝트 구조

```
Copi/
├── DB                       # MySQL 스키마(DDL) + 개발 중 사용한 쿼리 모음
├── pom.xml                  # 의존성/빌드 설정 (war, Java 17)
├── mvnw, mvnw.cmd           # Maven Wrapper
├── src/main/java
│   ├── com/example/demo
│   │   ├── Exam2411131Application.java
│   │   ├── config/          # WebSocket(STOMP·핸들러), 토스 결제 설정
│   │   ├── controller/      # 화면·API 컨트롤러
│   │   ├── dao/             # MyBatis Mapper
│   │   └── service/         # 비즈니스 로직
│   └── dto/                 # Member, Article, Chat, Gift, Heart, Pic, Present ...
├── src/main/resources
│   ├── application.yml      # 로컬 실행 설정
│   ├── application-example.yml
│   └── static/resource/     # common.css, 기본 이미지
└── src/main/webapp
    ├── WEB-INF/jsp
    │   ├── common/          # header, footer
    │   └── usr/             # member, article, message, chat, gift, point, map, home
    └── upload/              # 화면에서 참조하는 샘플 이미지
```

---

## 데이터베이스

`DB` 파일을 실행하면 `kgh` 데이터베이스와 아래 테이블이 만들어집니다.

| 테이블 | 설명 |
| --- | --- |
| `member` | 회원(아이디/비밀번호/이름/나이/성별/연락처/지역, 조회수·하트·포인트) |
| `pic` | 회원 프로필 사진 |
| `heart` | 회원 간 하트(좋아요) |
| `article` | 커뮤니티 게시글 |
| `articlePic` | 게시글 첨부 이미지 |
| `chat` | 실시간 채팅 메시지 |
| `gift` | 선물 카탈로그(이름·가격) |
| `giftPic` | 선물 이미지 |
| `present` | 선물 발송 내역(보낸 사람·받는 사람·메시지) |

> `DB` 파일에는 스키마 정의와 함께 개발 중 사용한 `SELECT`/`UPDATE` 쿼리가 섞여 있습니다.
> `messages`(쪽지) 테이블은 코드에서 사용하지만 스키마 정의가 들어 있지 않으므로, 쪽지 기능을 쓰려면 아래 정의를 먼저 실행하세요.

```sql
CREATE TABLE messages (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  senderId INT UNSIGNED NOT NULL,
  receiverId INT UNSIGNED NOT NULL,
  content TEXT NOT NULL,
  `timestamp` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (senderId) REFERENCES `member`(id),
  FOREIGN KEY (receiverId) REFERENCES `member`(id)
);
```

---

## 실행 방법

1. MySQL에 `kgh` 데이터베이스를 생성하고 `DB` 파일의 쿼리로 테이블을 만듭니다.
   기본 접속 정보는 `localhost:3307`, 계정은 `root`이며 `src/main/resources/application.yml`에서 바꿀 수 있습니다.
2. 아래 환경 변수를 설정합니다. (IntelliJ 실행 설정의 Environment variables 또는 터미널의 `export`)

| 환경 변수 | 설명 |
| --- | --- |
| `DB_PASSWORD` | 로컬 MySQL 계정 비밀번호 |
| `TOSS_CLIENT_KEY` | 토스페이먼츠 테스트 클라이언트 키 (`test_ck_...`) |
| `TOSS_SECRET_KEY` | 토스페이먼츠 테스트 시크릿 키 (`test_sk_...`) |

3. 파일 업로드 경로를 내 환경에 맞게 수정합니다. `application.yml`의 `custom.file.dir` 기본값이
   `C:/kgh/upload`(윈도우)이므로, 다른 OS에서는 존재하는 디렉터리 경로로 바꿔 주세요.
   (경로가 없으면 업로드 시 디렉터리를 새로 만들지만, 상위 경로 권한이 없으면 실패합니다.)
4. `./mvnw spring-boot:run` 으로 실행합니다.
5. 브라우저에서 `http://localhost:8080` 으로 접속합니다.

설정 항목의 전체 예시는 `src/main/resources/application-example.yml` 에 있습니다. 비밀번호와 키는 저장소에 커밋하지 말고 환경 변수로만 전달하세요.

---

## 구현 메모와 알려진 제한 사항

프로젝트를 처음 받아 실행하거나 코드를 읽을 때 참고할 점입니다.

- **결제 키 위치**: 결제창을 띄우는 `usr/point/toss.jsp`에는 테스트 클라이언트 키가 코드에 직접 적혀 있고,
  서버 쪽 결제 승인(`TossPaymentService`)만 `TOSS_SECRET_KEY`를 사용합니다.
  `application.yml`의 `payment.toss.success_url`/`fail_url` 값 역시 현재 코드에서 참조하지 않고 JSP에 지정된 URL을 씁니다.
  운영용으로 쓸 때는 키와 URL을 모두 환경 변수로 옮기는 것이 좋습니다.
- **카카오맵 키**: `usr/member/map.jsp`, `usr/member/join.jsp`의 JavaScript SDK URL에 앱 키가 그대로 들어 있습니다.
  지도가 뜨지 않으면 카카오 개발자 콘솔에서 해당 도메인을 등록하거나 새 키로 바꿔 주세요.
- **비밀번호 저장**: 회원 비밀번호를 해시 없이 그대로 저장하고 비교합니다. 학습용 구현이며, 실제 서비스로 확장하려면 BCrypt 등의 암호화가 필요합니다.
- **세션 기반 인증**: Spring Security 없이 `HttpSession`으로 로그인 상태만 확인합니다. 관리자/권한 구분은 없습니다.
- **업로드 파일**: 프로필·게시글 이미지는 로컬 디스크(`custom.file.dir`)에 저장하고 파일명만 DB에 기록합니다.

---

## 발표 자료

<details>
<summary>발표 자료(PPT) 슬라이드 보기 (21장)</summary>

<br>

![001](https://github.com/user-attachments/assets/ed0918c0-c323-4356-bad7-86a95d70802a)
![002](https://github.com/user-attachments/assets/057fd18b-c70a-4867-ac27-6ad43775a7d1)
![003](https://github.com/user-attachments/assets/8c390722-e6c5-472c-b5de-f6d3cdbbf328)
![004](https://github.com/user-attachments/assets/99c51918-6fcd-4da6-a7f3-347f6bbfdadf)
![005](https://github.com/user-attachments/assets/714b87b0-0059-434c-8b7c-26a6ba5506a6)
![006](https://github.com/user-attachments/assets/8e36f0c6-f4a7-45b7-aaf5-65816c9c26eb)
![007](https://github.com/user-attachments/assets/cef97340-c8c6-4384-aa90-6c1bfaa38d48)
![008](https://github.com/user-attachments/assets/c900a502-832a-482c-8d44-36979781a91f)
![009](https://github.com/user-attachments/assets/dfcc8fb9-e5f3-4a6d-9798-45aea1e0f41a)
![010](https://github.com/user-attachments/assets/8d585b0c-0404-4ad7-9d9b-3f1edf784f66)
![011](https://github.com/user-attachments/assets/a474712b-7b6f-4bbf-a745-9afd844cec56)
![012](https://github.com/user-attachments/assets/6e5cfe2e-17e8-420a-90fe-bd3e2a7ed12f)
![013](https://github.com/user-attachments/assets/4aa9b951-9d63-4e92-9798-bc41930cda9d)
![014](https://github.com/user-attachments/assets/63ed07b7-0be3-4464-9f40-0173e418ecd9)
![015](https://github.com/user-attachments/assets/a24710a8-6d0b-4023-b52d-4f603eb501f3)
![016](https://github.com/user-attachments/assets/77dec970-eb2e-4294-883b-cdefd8e9c030)
![017](https://github.com/user-attachments/assets/030f9016-ebbc-401a-b410-034072f1b1a5)
![018](https://github.com/user-attachments/assets/4688a4c1-3693-407c-933d-dbd9b9d946d4)
![019](https://github.com/user-attachments/assets/2631fee6-c12c-4efc-a4a5-bec6a0d86d46)
![020](https://github.com/user-attachments/assets/e84d37fc-bf11-424a-b590-8b7ca08b4edd)
![021](https://github.com/user-attachments/assets/2ef1ef0a-3b1f-4eb9-9512-bfcd7573d0ee)

</details>
