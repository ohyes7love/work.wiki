## 1. API 서버 최대 처리량
- 최대 처리량: 1379 TPS (Transactions Per Second)
- ![image](https://user-images.githubusercontent.com/70003300/227732867-49126e22-3897-4c16-8c29-a837359500ff.png)
- 최대 동시접속자수: 414명
- ![image](https://user-images.githubusercontent.com/70003300/227732906-727a856d-ffbc-475e-9dd7-23d621313164.png)
---

## 2. 최대 처리량 산정근거
- 임계점 까지 성능테스트를 통해 산정
- ![image](https://user-images.githubusercontent.com/70003300/227732997-6a3d9081-86a4-41ff-a413-a5ced99c9768.png)
- 테스트 환경:
  - 로컬 PC
  - 하드웨어: Intel(R) Core(TM) i5-7500 CPU @ 3.40GHz, 16GB RAM, 512GB SSD
- 성능테스트 방법:
  - Apache JMeter 부하테스트 도구를 이용하여 부하를 생성하고, 최대 처리량을 측정함.
  - 사용자를 점차 증가시키면서 처리량과 지연시간 등의 지표를 측정하고 처리량의 임계점을 확인하여 최대 처리량을 도출함.
- 성능테스트 결과:
  - 최대 처리량: 1379 TPS
  - ![image](https://user-images.githubusercontent.com/70003300/227732764-dedb6299-ddd8-4a56-9029-dffb288517c8.png)
  - 평균 응답시간: 313 ms
  - 최대 동시 접속자 수: 832명
- 결론:
  - 성능테스트 결과, API 서버는 최대 1379 TPS의 처리량을 보장하며, 최대 414명의 동시 접속자를 처리할 수 있음을 확인.
---

## 3. 테스트 구성
- 부하생성기: Jmeter
  - Thread 설정: 최대 2000명 까지 10분에 걸쳐 Ramp-up
  - 요청수 설정: 테스트 중지시까지 계속
- 테스트 구성
  - ![image](https://user-images.githubusercontent.com/70003300/227733264-658670e3-775f-4807-973e-1461e346f94d.png)

