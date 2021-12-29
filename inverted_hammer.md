
### 개요
역망치형이 발생한 시점을 반환<br>

```python
qspy.analysis.candle_pattern.inverted_hammer
```
<br>

**역망치형**: 대표적인 매수 신호 패턴으로, 다음 그림과 같이 캔들 몸통 위에만 꼬리가 생기는 패턴<br><br>
<img src="https://user-images.githubusercontent.com/74332652/147629211-6c42c32f-0048-437e-aa39-373a0001edf8.png" width="80">
<br>

**규칙**
* 양봉 생성: 당일 종가 > 당일 시가
* 저가와 시가가 같음: 당일 저가 == 당일 시가.

**파라미터**
* 꼬리 길이: (당일 고가 - 당일 종가) / 당일 종가 * 100
* 몸통 길이: (당일 종가 - 당일 시가) / 당일 시가 * 100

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
        저가를 나타내는 컬럼명
* **min_len_tail**: _float_, _**default**_: 0 <br>
        최소 꼬리 길이
* **min_len_body**: _float_, _**default**_: 0 <br>
        최소 몸통 길이
* **max_len_tail**: _float_, _**default**_: 30 <br>
        최대 꼬리 길이
* **max_len_body**: _float_, _**default**_: 30 <br>
        최대 몸통 길이

***

### 출력
* **cond**: _ndarray_ <br>
망치형이 발생한 시점이 True인 부울 배열

***

### 예시
```python
>>> from qspy.datasets import load_stock_data
>>> from qspy.analysis.candle_pattern import inverted_hammer
>>> data = load_stock_data("삼성전자")
>>> inverted_hammer(data)

array([False, False, False, ..., False, False, False])
```

