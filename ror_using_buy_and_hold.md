
### 개요
매수 시점을 입력받아 특정 기간만큼 보유한 뒤 매도했을 때의 수익률을 계산

```python
qspy.validation.ror_using_buy_and_hold
```


### 인자
* **data**: DataFrame<br>
        주가 데이터 (FinanceDataReader나 이 패키지를 통해 수집한 데이터 구조와 일치해야 함)
* **period**: int<br>
        보유 기간 (영업일)
* **buy_arr**: _array-like_,
        매수 시점을 나타내는 부울 배열 (True: 매수, False: 매수 X)
* **buy_col**: _str_, _**default**_: "Close"<br>
        패턴 발생 다음 날 매수 기준이 되는 컬럼 ("Close": 종가, "Open": 시가)
* **sell_col**: _str_, _**default**_: "Close"<br>
        보유 기간 이후 매도 기준이 되는 컬럼 ("Close": 종가, "Open": 시가)
* **fee_rate**: _float_, _**default**_: "0.15"<br>
        매매 수수료 (%)
* **tax_rate**: _float_, _**default**_: "0.3"<br>
        세금 (%)
***

### 출력
* **patt_ror_list**: _list_ <br>
각 매수 시점에서 매수했을 때의 수익률 목록

***

### 예시
```python
>>> from qspy.datasets import load_stock_data
>>> from qspy.analysis.candle_pattern import bullish_engulfing
>>> from qspy.validation import ror_using_buy_and_hold 
>>> data = load_stock_data('010240') # 데이터 불러오기
>>> patt = bullish_engulfing(data) # 상승장악형이 발생한 시점 계산
>>> ror_list = ror_using_buy_and_hold(data, 30, patt) 
>>> print(ror_list)

[-0.0856291294642857, 0.10388817204301076, 0.11342716627634661, -0.07086692124105011, -0.03497955508474576, -0.16678339999999997, -0.04942962753950339, 0.2955215456674473, -0.028167190889370933, 0.04812016412661196, 0.022813382687927108]
```

