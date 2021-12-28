
### 개요
하나의 종목 코드를 입력받아, 해당 데이터를 반환
```python
qspy.datasets.load_stock_data(stock_code, start_date=None, end_date=None, download=True)
```

***

### 인자
* **stock_code_or_name**: _str_<br>
수집할 종목 코드 혹은 이름
* **start_date**: _str_, _**default**_: None <br>
수집 시작 날짜: YYYY-MM-DD (None으로 입력시 상장일로 설정) 
* **end_date**: _str_, _**default**_: None <br>
수집 종료 날짜: YYYY-MM-DD (None으로 입력시 최근 개장일로 설정)
* **download**: _bool_, _**default**_: True <br>
수집한 데이터를 다운로드받을지 여부로, 기존 데이터가 있으면 병합됨

***

### 출력
* data: _DataFrame_
수집한 데이터

***

### 예시
```python
>>> from qspy.datasets import load_stock_data
>>> load_stock_data('010240')
```

![image](https://user-images.githubusercontent.com/74332652/147188052-d13e3e9d-10f7-46db-b5b3-d8b7afdd42aa.png)
