# 1. SQLite 명령어 쉘 기반 데이터베이스 실습

## 1) 실행 화면

<img width="600" height="400" alt="eqlite3 실행 화면" src="https://github.com/user-attachments/assets/e696bc3e-0cbb-45ff-85cc-327e6a0b6019" />

> sqlite3.exe 실행 화면

<img width="600" height="400" alt="INSERT, SELECT 화면" src="https://github.com/user-attachments/assets/e042f210-03cb-4ab8-bbfb-836be67c58ce" />

> CREATE TABLE 실행 및 .table 확인 화면

<img width="600" height="400" alt="CREATE TABLE,  table 화면" src="https://github.com/user-attachments/assets/6da90408-8286-495c-b2f3-256023a1e4f8" />

> INSERT 실행 및 SELECT 조회 결과 화면 (오류 메시지 포함)

<img width="600" height="400" alt="save,  open 화면" src="https://github.com/user-attachments/assets/0f013a4a-f3c2-4a80-8f32-11af4839b51a" />

> .save 및 .open 실행 화면

## 2) 실습 소감

> SQLite 환경에서 CREATE, INSERT, SELECT, UPDATE, DELETE 등 기본 SQL 명령어를 직접 실행해보며,\
SQL이 테이블 구조를 정의하고 데이터를 조작하는 방식을 실제로 확인했다.\
명령을 입력하면 데이터베이스가 이를 파싱하고, 최적의 실행 방법을 결정한 뒤 저장된 페이지를 읽거나 수정하여 결과를 반환한다는\
기본 동작 흐름(파싱 → 최적화 → 실행 계획 → 저장소 접근)도 자연스럽게 이해할 수 있었다.\
실습 과정에서 단일 명령이 곧바로 테이블 상태와 데이터 값에 반영되는 것을 보며 데이터베이스가 어떻게 구조를 조직하고,\
오류나 제약 조건을 통해 일관성을 유지하는지를 체험적으로 배웠다.\
이를 통해 이론적으로만 알고 있던 DB 동작 원리가 실제로 어떻게 수행되는지 더 명확하게 이해할 수 있었고,\
앞으로 더 복잡한 DBMS를 학습하는 데 기초가 되는 실질적 감각을 얻었다.
