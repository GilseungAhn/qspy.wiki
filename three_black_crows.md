
### 개요
흑삼병이 발생한 시점을 반환<br>

```python
qspy.analysis.candle_pattern.three_black_crows
```
<br>

**흑삼병**: 대표적인 매도 신호 패턴으로, 다음 그림과 같이 음봉이 사흘 연속 나오면서 종가가 사흘 연속 하락하는 캔들 패턴을 말합니다. <br><br>
<img src="https://user-images.githubusercontent.com/74332652/147196521-89a5f942-3240-4b65-a511-09bd1670fd1c.png" width="160">
<br>
**규칙**
* 전전일 종가 > 전일 종가 > 당일 종가
* 전전일 시가 > 전전일 종가
* 전일 시가 > 전일 종가
* 당일 시가 > 당일 종가



***

### 인자
* **data**: DataFrame<br>
        주가 데이터 (FinanceDataReader나 이 패키지를 통해 수집한 데이터 구조와 일치해야 함)
* **open_col**: _str_, _**default**_: "Open"<br>
        시가를 나타내는 컬럼명
* **close_col**: _str_, _**default**_: "Close"<br>
        종가를 나타내는 컬럼명

***

### 출력
* **cond**: _ndarray_ <br>
흑삼병이 발생한 시점이 True인 부울 배열

***

### 예시
```python
>>> from qspy.datasets import load_stock_data
>>> from qspy.analysis import three_black_crows
>>> data = load_stock_data("005930")
>>> three_black_crows(data)

array([False, False, False, ..., False, False, False])
```

