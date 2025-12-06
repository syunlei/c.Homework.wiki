# 온라인 SQL 체험 및 보고서 과제

## 1. 실습 환경 캡처

<img width="600" height="400" alt="0" src="https://github.com/user-attachments/assets/dea4ec9c-0313-43b1-a654-93cf6ae490cf" />

> 우측 상단 Select Database에서 MySQL 5.6을 지정한 후의 실습 환경 입니다.

## 2. SQL 실행 결과 캡처
### A-1. 구조 확인
<img width="1000" height="600" alt="1-1" src="https://github.com/user-attachments/assets/a3e61441-842a-4554-a9c1-f5597ef94cc0" />
<img width="1000" height="600" alt="1-2" src="https://github.com/user-attachments/assets/48cf8285-35c2-41b3-8f65-dcf3d4bceaa7" />

### A-2. 전체 조회
<img width="1000" height="600" alt="2-1" src="https://github.com/user-attachments/assets/ba27b6c6-f07d-480a-989a-2d03cffd471f" />
<img width="1000" height="300" alt="2-2" src="https://github.com/user-attachments/assets/18b85b34-88f1-4b7b-8811-f6a33cd18af0" />

### Error
<img width="800" height="600" alt="error" src="https://github.com/user-attachments/assets/5766a36a-48f6-45ae-82cf-e459ad3c426e" />
<img width="800" height="600" alt="error-result" src="https://github.com/user-attachments/assets/4ecff8f9-efe6-473f-86ba-21e4a6999df9" />


### B-1. 데이터 입력 (INSERT)
<img width="800" height="600" alt="3-1" src="https://github.com/user-attachments/assets/2a7d0d69-6bb8-4dbe-be44-29cc64b8d291" />
<img width="800" height="600" alt="4-1" src="https://github.com/user-attachments/assets/7557aa51-47c5-473c-887c-1d33e3520f0b" />
<img width="800" height="600" alt="4-2" src="https://github.com/user-attachments/assets/03001a8c-37ee-42cf-b8d5-23758adcdffa" />


### B-2. 데이터 수정 (UPDATE)
<img width="800" height="600" alt="5-1" src="https://github.com/user-attachments/assets/36053311-9b6b-48c2-9eda-c38c44a8680f" />
<img width="800" height="600" alt="6-1" src="https://github.com/user-attachments/assets/e695d235-16cb-4f60-aa32-a85f74719bcb" />
<img width="1000" height="600" alt="6-2" src="https://github.com/user-attachments/assets/8c707184-e27e-4c19-bd48-4ffa73d5e470" />


### B-3. 데이터 조회 (SELECT 조건)
<img width="800" height="600" alt="7-1" src="https://github.com/user-attachments/assets/4fec640e-4945-4616-a23f-52b8c30e92cb" />
<img width="1000" height="600" alt="7-2" src="https://github.com/user-attachments/assets/28170b45-fcae-49d0-b2aa-bb2953f215ba" />
<img width="800" height="600" alt="8-1" src="https://github.com/user-attachments/assets/02c90258-b014-4d83-9e0b-74a9ff3da2cf" />
<img width="1000" height="600" alt="8-2" src="https://github.com/user-attachments/assets/7776a112-56b2-4f4f-95fa-03b33aaceb99" />


### B-4. 데이터 삭제 (DELETE)
<img width="800" height="600" alt="9-1" src="https://github.com/user-attachments/assets/a9b4925f-87aa-48e1-8f97-17e7bd14fb6f" />
<img width="800" height="600" alt="10-1" src="https://github.com/user-attachments/assets/96df4b88-6d3b-455f-94ed-c4fa0ef5b9cf" />
<img width="800" height="600" alt="11-1" src="https://github.com/user-attachments/assets/a5eaa8e2-970e-41d3-9166-f2207fb2f0de" />
<img width="1000" height="600" alt="11-2" src="https://github.com/user-attachments/assets/32c765b4-6b27-4e31-b527-c6ce66cb2c2b" />


## 3. 개념 정리

### 관계 스키마 vs 속성
> 관계 스키마는 하나의 테이블을 정의하는 전체 구조로, 테이블 이름, 속성 목록, 자료형, 제약 조건 등을 포함하는 설계도에 해당한다. 반면 속성은 이 설계도를 구성하는 개별 열(column)이며, 실제 데이터가 저장되는 단위 요소이다. 즉, 관계 스키마는 테이블의 구조 전체를 정의하는 상위 개념이고, 속성은 그 구조를 이루는 최소 단위이다.

### DROP vs DELETE
> DELETE는 테이블 구조를 유지한 채 특정 조건을 만족하는 데이터만 삭제하는 DML 명령어이다.
반면 DROP은 테이블의 구조 자체를 데이터베이스에서 완전히 제거하는 DDL 명령어로, 스키마와 모든 데이터가 함께 사라진다. 따라서 DELETE는 행을 지우는 명령이고, DROP은 테이블이라는 객체 자체를 제거하는 명령이라는 점에서 근본적인 차이가 있다.