# 소개팅 웹사이트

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

## 실행 방법

1. MySQL에 `kgh` 데이터베이스를 생성하고 `DB` 파일의 쿼리로 테이블을 만듭니다.
2. 아래 환경 변수를 설정합니다. (IntelliJ 실행 설정의 Environment variables 또는 터미널의 `export`)

| 환경 변수 | 설명 |
| --- | --- |
| `DB_PASSWORD` | 로컬 MySQL 계정 비밀번호 |
| `TOSS_CLIENT_KEY` | 토스페이먼츠 테스트 클라이언트 키 (`test_ck_...`) |
| `TOSS_SECRET_KEY` | 토스페이먼츠 테스트 시크릿 키 (`test_sk_...`) |

3. `./mvnw spring-boot:run` 으로 실행합니다.

설정 항목의 전체 예시는 `src/main/resources/application-example.yml` 에 있습니다. 비밀번호와 키는 저장소에 커밋하지 말고 환경 변수로만 전달하세요.
