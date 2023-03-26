### 1. 테스트 구성도
- ![image](https://user-images.githubusercontent.com/70003300/227525520-c297c0ba-135e-43f3-97e4-24d0801c4cdc.png)
---

### 2. 시퀀스 채번 테스트
- 압축 해제된 폴더의 index.html 파일을 실행합니다.
  - ![image](https://user-images.githubusercontent.com/70003300/227523311-60366244-e008-40d8-9f38-b472f6a4fc74.png)
- "seq 요청" 버튼을 클릭하면 json 형태로 응답받아 시퀀스 번호를 화면에 출력합니다.
  - ![image](https://user-images.githubusercontent.com/70003300/227525207-e2a34ba2-374b-4c36-bda5-7440af27a9ea.png)
---

### 3. GUID 채번 테스트
- "guid 요청" 버튼을 클릭하면 json 형태로 응답받아 guid를 화면에 출력합니다.
  - guid 생성 규칙(yyyyMMddHHmmssSSS(17) + guid생성요청시스템코드(3) + guid생성요청시스템노드번호(2) + guid생성요청시스템인스턴스번호(2) + 랜덤String(6) = 30자리)
  - ![image](https://user-images.githubusercontent.com/70003300/227527012-0804fb4a-27f4-4a6b-ab04-f9cbfd8f7e77.png)
---

### 4. 시퀀스 날짜변경 테스트 & 시퀀스 최대값 테스트
- "이전날짜로 변경" 버튼을 클릭하여 redis에 관리중인 seq의 날짜를 이전날짜로 변경합니다.
  - "seq 요청" 버튼을 클릭하여 seq가 1로 조회되는지 확인합니다.
  - ![image](https://user-images.githubusercontent.com/70003300/227529093-a0f77f2d-25d6-4dfe-92b1-90cac9acc394.png)

- "시퀀스 최대값 변경" 버튼을 클릭하여 redis의 seq 값을 '9999999998'로 변경합니다.
  - "seq 요청" 버튼을 클릭하면 '9999999999' 값이 조회되고, 다시 조회하면 오류가 발생합니다.
  - ![image](https://user-images.githubusercontent.com/70003300/227530177-47d75aa3-fc22-4758-b615-7b14168339e6.png)
---

### 5. 시퀀스 초기화
- "시퀀스초기화" 버튼을 클릭하여 시퀀스의 값을 0으로 초기화합니다.
  - ![image](https://user-images.githubusercontent.com/70003300/227531558-d34b6d05-549d-401e-b3bc-b2de0d4cac84.png)
