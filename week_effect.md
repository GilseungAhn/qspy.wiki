
### 개요
요일에 따른 매수 시점 배열과 매도 시점 배열을 반환<br>

```python
qspy.analysis.calendar_effect.week_effect
```
<br>


### 인자
* **data**: DataFrame<br>
        주가 데이터 (FinanceDataReader나 이 패키지를 통해 수집한 데이터 구조와 일치해야 함)
* **buy_weekday**: _int_, _**default**_: 0<br>
        매수 요일 (0: 월요일, 1: 화요일, 2: 수요일, 3: 목요일, 4: 금요일)
* **sell_weekday**: _int_, _**default**_: 4<br>
        매도 요일 (0: 월요일, 1: 화요일, 2: 수요일, 3: 목요일, 4: 금요일)

***

### 출력
* **(buy_arr, sell_arr)**: _ndarray_ <br>
매수 시점 배열과 매도 시점 배열로 구성된 튜플

***

### 예시
```python
>>> from qspy.datasets import load_stock_data
>>> from qspy.analysis.calendar_effect import week_effect
>>> data = load_stock_data("삼성전자")
>>> buy_arr, sell_arr = week_effect(data)
>>> print(buy_arr[:10])
[False False False False False False False  True  True False]
>>> print(sell_arr[:10])
[False False False  True  True False False False False False]
```

