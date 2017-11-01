* tsdb 내 데이터 삭제법
```
./tsdb scan 날짜 sum metric tag=some --delete
./tsdb scan 2017/01/01 sum spo2 patient=p_LeeSooKyung --delete
```
* tsdb 실행 시 외부에서 접속이 안될 경우 5000번 이상의 포트를 사용하자.