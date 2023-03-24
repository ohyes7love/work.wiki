## JDK17
- 

## Spring boot
- Java 기반 웹 애플리케이션 개발을 쉽고 빠르게 하기위해 선택한 프레임워크입니다.
---

## Rest API
- HTTP 프로토콜을 기반으로 클라이언트와 서버 간에 데이터를 주고받기 위해 사용하였습니다.
---

## Nginx
- 다중 서버 환경에서 Load Balancer 기능을 사용하기 위해 사용하였습니다.
---

## Redis
- In Memory 데이터 저장소로 시퀀스 채번 시 데이터 저장 용도로 사용하였으며, DB보다 높은 성능 처리를 위해 사용하였습니다.
  ### Lettuce
  - redis와 빠른속도로 통신하여 데이터를 조회, 저장하기 위한 용도로 사용하였습니다.
  ### Redisson
  - redis 분산 lock을 구현하기 위해 사용하였습니다. 
  - Redisson이 Lettuce에 비해 Lock 획득 방식에서 redis에 부담을 덜 주기에 사용하였습니다. 
---

