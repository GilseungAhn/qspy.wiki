
### 개요
적삼병이 발생한 시점을 반환<br>

```python
qspy.analysis.candle_pattern.three_white_soldiers
```
<br>

**적삼병**: 대표적인 매수 신호 패턴으로, 다음 그림과 같이 양봉이 사흘 연속 나오면서 종가가 사흘 연속 오르는 캔들 패턴을 말합니다. <br><br>
<img src="https://user-images.githubusercontent.com/74332652/147195999-3f899f57-b8c6-4fae-ac84-ac820bedee1b.png" width="160">
<br>
* 전전일 종가 < 전일 종가 < 당일 종가
* 전전일 시가 < 전전일 종가
* 전일 시가 < 전일 종가
* 당일 시가 < 당일 종가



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
적삼병이 발생한 시점이 True인 부울 배열

***

### 예시
```python
>>> from qspy.datasets import load_stock_data
>>> from qspy.analysis import three_white_soldiers
>>> data = load_stock_data("005930")
>>> three_white_soldiers(data)

array([False, False, False, ..., False, False, False])
```

