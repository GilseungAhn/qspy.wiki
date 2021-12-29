
### 개요
하락 장악형이 발생한 시점을 반환<br>

```python
qspy.analysis.candle_pattern.bearish_engulfing
```
<br>

**하락장악형**: 대표적인 매도 신호 패턴으로, 다음 그림과 같이 양봉을 완전히 감싸는 음봉이 출현한 패턴<br><br>
<img src="https://user-images.githubusercontent.com/74332652/147194513-3da9291e-a5cf-4d20-86a9-ab92c9013717.png" width="160">
<br>
**규칙**
* 전일에 양봉 생성: 전일 시가 < 전일 종가
* 당일에 음봉 생성: 당일 시가 > 당일 종가
* 전일 양봉이 당일 음봉에 포함: (전일 고가 < 당일 시가) & (전일 저가 > 당일 종가).


***

### 인자
* **data**: DataFrame<br>
        주가 데이터 (FinanceDataReader나 이 패키지를 통해 수집한 데이터 구조와 일치해야 함)
* **open_col**: _str_, _**default**_: "Open"<br>
        시가를 나타내는 컬럼명
* **close_col**: _str_, _**default**_: "Close"<br>
        종가를 나타내는 컬럼명
* **high_col**: _str_, _**default**_: "High"<br>
        고가를 나타내는 컬럼명
* **low_col**: _str_, _**default**_: "Low"<br>
        저가 나타내는 컬럼명

***

### 출력
* **cond**: _ndarray_ <br>
하락장악형이 발생한 시점이 True인 부울 배열

***

### 예시
```python
>>> from qspy.datasets import load_stock_data
>>> from qspy.analysis import bearish_engulfing
>>> data = load_stock_data("005930")
>>> bearish_engulfing(data)

array([False, False, False, ..., False, False, False])
```

