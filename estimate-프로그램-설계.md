# 1. 목표 기능
* 견적서 자동 발급
* 견적 발급 이력 (optional)
* 견적서를 PDF로 저장

# 2. 화면 UI 설계
## 2-(1). index.html
 
```
업체명:   (텍스트 필드)               담당자: (텍스트 필드)

제품명            수량             금액
__________________________________________________
(콤보박스)      (콤보박스)      (텍스트 필드)
(콤보박스)      (콤보박스)      (텍스트 필드)
___________________________________________________
     합                 계     000000000원 (VAT 별도)

* 견적 금액은 1년 기준입니다.

                                    [견적서 출력(result.html)]
```

## 2-(2). result.html

기능
* 견적서 다운로드 (pdf)

```
견적번호: YYYYMMDD-NN                                                     [인쇄(버튼)]
                                      견 적 서
                                     ==========

                                                              
_________________________________________________________________________________         
OOO(회사명) OOO 귀하                |    | 사업자 등록번호: OOO-OO-OOOOO
견적일자: YYYY.MM.DD                | 공 | 상호: OOO
견적 유효기간: YYYY.MM.DD            |    | 전화: OO-OOO-OOOO
____________________________________| 급 | 대표이사: OOO    (도장 이미지 첨부)
                                    |    | 소재지: 
                                    | 자 | 업태및종목:
* 아래와 같이 견적합니다.
___________________________________________________________________________________  
번호        제품명         수량          금액
___________________________________________________________________________________  
1            AAA          10                원/년
2            BBB          20                원/년
___________________________________________________________________________________ 
합계 금액 |                              OOOOOO원/년 (VAT 별도)
___________________________________________________________________________________ 


                          [견적서 생성 일자: YYYY.MM.DD hh:mm:ss]

                             
```

# 3. 테이블 설계

## 3-(1). 제품 테이블

| 컬럼명 | 타입 | 제약조건 | 설명 |
| :---: | :---: | :-----: | :---: |
| id | integer | NotNull, PK, AutoIncrement | Primary Key |
| item_name | varchar(20) | NotNull | 제품명 |
| unit_price | integer | NotNull | 가격 |

## 3-(2). 수신자 테이블

| 컬럼명 | 타입 | 제약조건 | 설명 |
| :---: | :---: | :-----: | :---: |
| id | integer | NotNull, PK, AutoIncrement | - |
| receiver_company | varchar(20) | NotNull | - |
| receiver_name	| varchar(20) |	NotNull | - |
| estimate_date | datetime | NotNull | 견적 일자 |
 
## 3-(3). 공급자 테이블

| 컬럼명 | 타입 | 제약조건 | 설명 |
| :---: | :---: | :-----: | :---: |
| corporate_reg_number | integer | NotNull, PK | 사업자 등록 번호 |
| corporate_name | varchar(20) | NotNull | - |
| tel |	integer | NotNull | - |
| ceo |	varchar(20) | NotNull | - |
| address | varchar(20) | NotNull | - |
| business_type | varchar(20) |	NotNull | 업태 |
| business_item	| varchar(20) |	NotNull | 종목 |

4. 처리 흐름 설계

```
URL	                View		Template
-----------------------------------------------------

/estimate/         -->   index()   -->  index.html
/estimate/result/  -->	 result()  -->	result.html
```