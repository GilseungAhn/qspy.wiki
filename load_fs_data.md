
### 개요
재무 제표 데이터를 반환
```python
qspy.datasets.load_fs_data(stock_code_list, account_list, year, quarter, consolidated=True, period="1Y", add_date=True)
```


***

### 인자
* **stock_code_or_name_list**: _array like_<br>
수집할 종목 코드 혹은 이름으로 구성된 배열

* **account_list**: _array-like_<br>
수집할 계정명으로 구성된 배열<br>
계정명 목록: ```["유동자산", "비유동자산", "자산총계", "유동부채", "비유동부채", "부채총계", "자본금", "이익잉여금", "자본총계", "매출액", "영업이익", "법인세차감전 순이익", "당기순이익"]```

* **year**: _int_<br>
사업 연도
* **quarter**: _int_<br>
사업 분기
* **consolidate**: _bool_, **_default_**: ```True```<br>
        연결 재무 제표를 사용할 것인지 여부 (단, True여도 연결 재무 제표를 발표하지 않는 기업은 개별 재무 제표를 사용)
* **period**: _str_<br>
        누적 기간 (1Y, 2Q, 1Q)
        (예: quarter = "2021-2", period = "1Y"; 2020년 2분기부터 2021년 2분기까지 1년 동안의 누적 재무지표 (예: 매출액)
    
* **missing**: _bool_, **_default_**: ```"fillna"```<br>
데이터가 없을 경우에 처리 방법 (```"fillna"```: 결측으로 채움, ```"raise"```: 오류 발생)

* **add_date**: _bool_, **_default_**: `False`<br>
사업 보고서가 등록된 날짜를 포함할 것인지 여부


***
### 출력
* **data**: _DataFrame_ <br>
행이 기업이고 열이 [계정명 + 날짜]인 데이터프레임


***
### 예시
```python
>>> from qspy.datasets import load_fs_data
>>> stock_code_list = ["000120", "065650"]
>>> account_list = ["매출액", "영업이익", "당기순이익"]
>>> load_fs_data(stock_code_list, account_list, 2020, 2, add_date = False)
```

![image](https://user-images.githubusercontent.com/74332652/147185693-310650ef-c9a2-4e40-b67e-27182bcce5c2.png)

