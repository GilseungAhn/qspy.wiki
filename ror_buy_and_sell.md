
### 개요
매수 시점 목록과 매도 시점 목록을 입력받아, 각 매수 시점에서 매수해서 가장 가까운 매도 시점에 매도했을 때의 수익률을 계산하여 반환

```python
qspy.validation.ror_buy_and_hold
```


### 인자
* **data**: DataFrame<br>
        주가 데이터 (FinanceDataReader나 이 패키지를 통해 수집한 데이터 구조와 일치해야 함)
* **buy_arr**: _array-like_,
        매수 시점을 나타내는 부울 배열 (True: 매수, False: 매수 X)
* **sell_arr**: _array-like_,
        매도 시점을 나타내는 부울 배열 (True: 매도, False: 매도 X)
* **buy_col**: _str_, _**default**_: "Close"<br>
        매수 기준이 되는 컬럼 ("Close": 종가, "Open": 시가)
* **sell_col**: _str_, _**default**_: "Close"<br>
        매도 기준이 되는 컬럼 ("Close": 종가, "Open": 시가)
* **fee_rate**: _float_, _**default**_: "0.15"<br>
        매매 수수료 (%)
* **tax_rate**: _float_, _**default**_: "0.3"<br>
        세금 (%)
***

### 출력
* **patt_ror_list**: _list_ <br>
각 매수 시점에서 매수하고 각 매도 시점에서 매도했을 때의 수익률 목록

***

### 예시
```python
>>> from qspy.datasets import load_stock_data
>>> from qspy.validation import ror_buy_and_sell
>>> data = load_stock_data('삼성전자', '2020-01-01', '2020-01-31') # 데이터 불러오기
>>> buy_arr = [False] * 20; buy_arr[0] = True # 매수 시점 정의
>>> sell_arr = [False] * 20; sell_arr[10] = True # 매도 시점 정의
>>> ror_list = ror_buy_and_sell(data, buy_arr, sell_arr) 
>>> print(ror_list)
[0.09602382246376812]
```

