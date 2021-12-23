
### 개요
수집 가능한 종목 목록을 반환
```python
qspy.datasets.load_stock_list(market="all", including_futures=False, return_name_and_code_only=True)
```

***

### 인자
* **market**: _str_, **_default_**= "all"<br>
반환할 종목이 속한 시장 {`"all"`, `"KOSPI"`, `"KOSDAQ"`}
<br> - "all": 전체 종목 (코스피 + 코스닥)
<br> - "KOSPI": 코스피 종목
<br> - "KOSDAQ": 코스닥 종목

* **including_futures**: _bool_, **_default_**= False<br>
선물 종목을 포함할 것인지 여부
<br>        - True: 선물 종목을 포함
<br>        - False: 선물 종목을 미포함

* **return_name_only**: _bool_, **_default_**=True<br>
        출력 타입 결정
<br>        - True: 종목 이름과 코드만 반환
<br>        - False: 종목 정보도 같이 포함

***
### 출력
* **stock_list**: _DataFrame_<br>
조건에 맞는 종목 정보
***
### 예시
```python
>>> from qspy.datasets import load_stock_list
>>> load_stock_list()
```

![image](https://user-images.githubusercontent.com/74332652/147185646-728d885b-aa46-42f1-a8ec-c94eae1c7f55.png)

