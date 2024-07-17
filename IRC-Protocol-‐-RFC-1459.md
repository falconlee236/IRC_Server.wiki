[RFC 1459](https://datatracker.ietf.org/doc/html/rfc1459)  
[Response 양식](https://rfc.keepwork.ing/rfc1459)  
[Reference github](https://github.com/YESHYUNGSEOK/IRC)

# 0. 과제에서 요구하는 명령어는 KICK, INVITE, TOPIC, MODE

# 1. Introduction
## 1.2 Clients
* 고유한 nickname으로 사용자를 구분한다.
* 각 nickname의 최대 길이는 9자
* 서버는 각 client에 대해서 다음 정보를 유지해야한다.
  1. client에서 실행하는 host(컴퓨터)의 이름
  2. host에서 실행하는 client의 username
  3. client가 연결된 서버의 정보 (ip, port)
### 1.2.1 Operators
* 일반 user (clients)와는 다른 존재
* IRC 네트워크를 유지 관리하는 함수를 수행한다.
* 서버와의 연결을 해제하거나 서버를 재 연결하는 등의 역할을 수행한다.
* 오직 operator들만 __squit__, __connect__ 명령어를 수행한다.
## 1.3 Channels
