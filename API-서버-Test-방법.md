### 1. 테스트 구성도
- ![image](https://user-images.githubusercontent.com/70003300/227525520-c297c0ba-135e-43f3-97e4-24d0801c4cdc.png)
---

### 2. 시퀀스 채번 테스트
- 압축 해제된 폴더의 index.html 파일을 실행한다.
- ![image](https://user-images.githubusercontent.com/70003300/227523311-60366244-e008-40d8-9f38-b472f6a4fc74.png)
- seq 요청 버튼을 클릭하면 json 형태로 응답받아 시퀀스 번호를 화면에 출력한다.
- ![image](https://user-images.githubusercontent.com/70003300/227525207-e2a34ba2-374b-4c36-bda5-7440af27a9ea.png)
---

### 3. GUID 채번 테스트
- guid 요청 버튼을 클릭하면 json 형태로 응답받아 guid를 화면에 출력한다.
- guid 생성 규칙(yyyyMMddHHmmssSSS(17) + guid생성요청시스템코드(3) + guid생성요청시스템노드번호(2) + guid생성요청시스템인스턴스번호(2) + 랜덤String(6) = 30자리)
- ![image](https://user-images.githubusercontent.com/70003300/227527012-0804fb4a-27f4-4a6b-ab04-f9cbfd8f7e77.png)
