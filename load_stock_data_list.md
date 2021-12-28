
### 개요
여러 종목 데이터를 수집하여 전달
```python
qspy.datasets.load_stock_data_list(stock_code_list, start_date=None, end_date=None, download=True, sleep_time_between_load=1, sleep_time_connection_out=15)
```

### 인자
* **stock_code_or_name_list**: _array like_<br>
수집할 종목 코드 혹은 이름으로 구성된 배열
* **start_date**: _str_, _**default**_: None <br>
수집 시작 날짜: YYYY-MM-DD (None으로 입력시 상장일로 설정) 
* **end_date**: _str_, _**default**_: None <br>
수집 종료 날짜: YYYY-MM-DD (None으로 입력시 최근 개장일로 설정)
* **download**: _bool_, _**default**_: True <br>
수집한 데이터를 다운로드받을지 여부로, 기존 데이터가 있으면 병합됨
* **sleep_time_between_load**: _int_, _**default**_: 1<br>
한 데이터를 수집하고 나서 기다리는 시간(초)
* **sleep_time_connection_out**: _int_, _**default**_: 15
연결이 끊겼을 때 기다리는 시간(분)


### 출력
* data_list: _list_
수집한 데이터 목록

### 예시
```python
>>> from qspy.datasets import load_stock_data_list
>>> data_list = load_stock_data_list(['010240', '145020'])
>>> print(data_list)
```

![image](https://user-images.githubusercontent.com/74332652/147189719-f37a769d-f815-4860-9861-6fc48d6cceaf.png)