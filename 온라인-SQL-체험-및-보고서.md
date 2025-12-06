# 온라인 SQL 체험 및 보고서 과제

## 1. 실습 환경 캡처

<img width="700" height="500" alt="0" src="https://github.com/user-attachments/assets/dea4ec9c-0313-43b1-a654-93cf6ae490cf" />

> 우측 상단 Select Database에서 MySQL 5.6을 지정한 후의 실습 환경 입니다.

## 2. SQL 실행 결과 캡처
### A-1. 구조 확인
<img width="700" height="500" alt="1-1" src="https://github.com/user-attachments/assets/a3e61441-842a-4554-a9c1-f5597ef94cc0" />
<img width="700" height="300" alt="1-2" src="https://github.com/user-attachments/assets/48cf8285-35c2-41b3-8f65-dcf3d4bceaa7" />

### A-2. 전체 조회
<img width="700" height="500" alt="2-1" src="https://github.com/user-attachments/assets/ba27b6c6-f07d-480a-989a-2d03cffd471f" />
<img width="700" height="300" alt="2-2" src="https://github.com/user-attachments/assets/18b85b34-88f1-4b7b-8811-f6a33cd18af0" />


### B-1. 데이터 입력 (INSERT)
<img width="700" height="500" alt="error" src="https://github.com/user-attachments/assets/5766a36a-48f6-45ae-82cf-e459ad3c426e" />
<img width="700" height="300" alt="77-1" src="https://github.com/user-attachments/assets/44131b33-d2f7-474c-9166-883623cc1fdf" />


### B-2. 데이터 수정 (UPDATE)
<img width="700" height="500" alt="5-1" src="https://github.com/user-attachments/assets/36053311-9b6b-48c2-9eda-c38c44a8680f" />
<img width="700" height="300" alt="6-2" src="https://github.com/user-attachments/assets/8c707184-e27e-4c19-bd48-4ffa73d5e470" />


### B-3. 데이터 조회 (SELECT 조건)
<img width="700" height="500" alt="7-1" src="https://github.com/user-attachments/assets/4fec640e-4945-4616-a23f-52b8c30e92cb" />
<img width="700" height="300" alt="33-1" src="https://github.com/user-attachments/assets/4a9a498d-bc21-4f51-abc0-9df9247e184f" />


### B-4. 데이터 삭제 (DELETE)
<img width="700" height="500" alt="44" src="https://github.com/user-attachments/assets/110178b8-2b0d-4331-a1ef-52f4efd35f78" />
<img width="700" height="300" alt="11-2" src="https://github.com/user-attachments/assets/32c765b4-6b27-4e31-b527-c6ce66cb2c2b" />


## 3. 개념 정리

### 관계 스키마 vs 속성
> `관계 스키마`는 테이블을 정의하는 구조로, 테이블 이름, 속성 목록, 자료형, 제약 조건 등을 포함하는 설계도에 해당한다.\
`속성`은 설계도를 구성하는 개별 열(column)이며, 실제 데이터가 저장되는 단위이다.\
즉, `관계 스키마`는 테이블의 구조 전체를 정의하는 개념이고, `속성`은 그 구조를 이루는 단위이다.\
`관계 스키마`가 `속성`보다 상위 개념이라는 점에서 차이가 있다.

### DROP vs DELETE
> `DROP`은 테이블의 구조 자체를 데이터베이스에서 제거하는 명령어로, 모든 데이터가 사라진다.\
`DELETE`는 테이블 구조를 유지한 상태로 특정 조건을 만족하는 데이터만 삭제하는 DML 명령어이다.\
즉, `DROP`은 테이블 자체를 제거하는 명령이고, `DELETE`는 특정 행을 지우는 명령이라는 점에서 차이가 있다.

