Welcome to the airbnb wiki!

### API Document
- POSTMAN Document 사용
- [링크](https://documenter.getpostman.com/view/15316683/TzRa8Qes#54c4e931-2a52-4cc7-8836-f233f253f928)

### DB 설계
<img src="https://team09-airbnb.s3.ap-northeast-2.amazonaws.com/airbnb-erd.png" style="zoom:50%;" />
- 가장 고민 되었던 부분 : "location 정보는 어떻게 저장을 할 것 인가?"
  - 처음에는 위도 경도 값을 각각 Decimal(숫자) 형태로 저장해서 범위 검색을 진행하려고 했다
    
  - `POINT` 데이터 타입 사용
    - (+) 도형 정보를 관리할 수 있는 데이터 타입
    - (+) 공간 인덱스인 R-Tree 인덱스를 사용 : 공간에 대한 연산, 검색에 최적화된 index

### 프론트 데모
![](https://team09-airbnb.s3.ap-northeast-2.amazonaws.com/FE%E1%84%83%E1%85%A6%E1%84%86%E1%85%A9.gif)