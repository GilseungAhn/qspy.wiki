
### 개요
월중 시기에 따른 매수 시점 배열과 매도 시점 배열을 반환<br>

```python
qspy.analysis.calendar_effect.month_effect
```
<br>


### 인자
* **data**: DataFrame<br>
        주가 데이터 (FinanceDataReader나 이 패키지를 통해 수집한 데이터 구조와 일치해야 함)
* **buy_day**: _int_, _**default**_: "last"<br>
        매수 시기 ("start": 월초, "mid": 월중, "end": 월말)
* **sell_day**: _int_, _**default**_: "begin"<br>
        매도 시기 ("start": 월초, "mid": 월중, "end": 월말)

***

### 출력
* **(buy_arr, sell_arr)**: _ndarray_ <br>
매수 시점 배열과 매도 시점 배열로 구성된 튜플

***

### 예시
```python
>>> from qspy.datasets import load_stock_data
>>> from qspy.analysis.calendar_effect import month_effect
>>> data = load_stock_data("삼성전자")
>>> buy_arr, sell_arr = week_effect(data)
>>> print(buy_arr[:30])
[False False False False False False False False False False False False
 False False False False False False False  True False False False False
 False False False False False False]
>>> print(sell_arr[:30])
[ True False False False False False False False False False False False
 False False False False False False False False  True False False False
 False False False False False False]
```

