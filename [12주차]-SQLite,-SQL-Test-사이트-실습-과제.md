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

# 2. 온라인 SQL 체험 및 보고서 과제

## 1) 실습 환경 캡처

<img width="600" height="400" alt="0" src="https://github.com/user-attachments/assets/dea4ec9c-0313-43b1-a654-93cf6ae490cf" />

> 우측 상단 Select Database에서 MySQL 5.6을 지정한 후의 실습 환경 입니다.

## 2) SQL 실행 결과 캡처
### A-1
<img width="1000" height="600" alt="1-1" src="https://github.com/user-attachments/assets/a3e61441-842a-4554-a9c1-f5597ef94cc0" />
<img width="1000" height="600" alt="1-2" src="https://github.com/user-attachments/assets/48cf8285-35c2-41b3-8f65-dcf3d4bceaa7" />

### A-2
<img width="1000" height="600" alt="2-1" src="https://github.com/user-attachments/assets/ba27b6c6-f07d-480a-989a-2d03cffd471f" />
<img width="1000" height="300" alt="2-2" src="https://github.com/user-attachments/assets/18b85b34-88f1-4b7b-8811-f6a33cd18af0" />

### Error
<img width="800" height="600" alt="error" src="https://github.com/user-attachments/assets/5766a36a-48f6-45ae-82cf-e459ad3c426e" />
<img width="800" height="600" alt="error-result" src="https://github.com/user-attachments/assets/4ecff8f9-efe6-473f-86ba-21e4a6999df9" />


### B-1
<img width="800" height="600" alt="3-1" src="https://github.com/user-attachments/assets/2a7d0d69-6bb8-4dbe-be44-29cc64b8d291" />
<img width="800" height="600" alt="4-1" src="https://github.com/user-attachments/assets/7557aa51-47c5-473c-887c-1d33e3520f0b" />
<img width="800" height="600" alt="4-2" src="https://github.com/user-attachments/assets/03001a8c-37ee-42cf-b8d5-23758adcdffa" />


### B-2
<img width="800" height="600" alt="5-1" src="https://github.com/user-attachments/assets/36053311-9b6b-48c2-9eda-c38c44a8680f" />
<img width="800" height="600" alt="6-1" src="https://github.com/user-attachments/assets/e695d235-16cb-4f60-aa32-a85f74719bcb" />
<img width="1000" height="600" alt="6-2" src="https://github.com/user-attachments/assets/8c707184-e27e-4c19-bd48-4ffa73d5e470" />


### B-3
<img width="800" height="600" alt="7-1" src="https://github.com/user-attachments/assets/4fec640e-4945-4616-a23f-52b8c30e92cb" />
<img width="1000" height="600" alt="7-2" src="https://github.com/user-attachments/assets/28170b45-fcae-49d0-b2aa-bb2953f215ba" />
<img width="800" height="600" alt="8-1" src="https://github.com/user-attachments/assets/02c90258-b014-4d83-9e0b-74a9ff3da2cf" />
<img width="1000" height="600" alt="8-2" src="https://github.com/user-attachments/assets/7776a112-56b2-4f4f-95fa-03b33aaceb99" />


### B-4
<img width="800" height="600" alt="9-1" src="https://github.com/user-attachments/assets/a9b4925f-87aa-48e1-8f97-17e7bd14fb6f" />
<img width="800" height="600" alt="10-1" src="https://github.com/user-attachments/assets/96df4b88-6d3b-455f-94ed-c4fa0ef5b9cf" />
<img width="800" height="600" alt="11-1" src="https://github.com/user-attachments/assets/a5eaa8e2-970e-41d3-9166-f2207fb2f0de" />
<img width="1000" height="600" alt="11-2" src="https://github.com/user-attachments/assets/32c765b4-6b27-4e31-b527-c6ce66cb2c2b" />


## 3) 개념 정리

### 관계 스키마 vs 속성
> 관계 스키마는 하나의 테이블을 정의하는 전체 구조로, 테이블 이름, 속성 목록, 자료형, 제약 조건 등을 포함하는 설계도에 해당한다. 반면 속성은 이 설계도를 구성하는 개별 열(column)이며, 실제 데이터가 저장되는 단위 요소이다. 즉, 관계 스키마는 테이블의 구조 전체를 정의하는 상위 개념이고, 속성은 그 구조를 이루는 최소 단위이다.

### DROP vs DELETE
> DELETE는 테이블 구조를 유지한 채 특정 조건을 만족하는 데이터(튜플)만 삭제하는 DML 명령어이다.
반면 DROP은 테이블의 구조 자체를 데이터베이스에서 완전히 제거하는 DDL 명령어로, 스키마와 모든 데이터가 함께 사라진다. 따라서 DELETE는 행을 지우는 명령이고, DROP은 테이블이라는 객체 자체를 제거하는 명령이라는 점에서 근본적인 차이가 있다.
