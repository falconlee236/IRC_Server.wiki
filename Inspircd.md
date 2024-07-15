# 기본적인 사용법
`inspircd --runasroot --nofork --debug` 명렁어로 실행을한다
이러면 fork를 뜨지 않고 서버가 돌아가기 때문에 SIGINT로 서버를 끌 수 있다.

# 서버 비밀번호 설정 방법
__현재 docker + apt package manager로 설치한 환경 기준 설명__
`/etc/inspircd`에 위치한 `inspircd.conf` 파일을 연다.

즉 `vim /etc/inspircd/inspircd.conf` 명렁어 수행
![image](https://github.com/user-attachments/assets/9646edc6-d0cf-4933-ac05-54dd2f09db5d)

connect에 _password_ 항목을 추가하고 비밀번호를 설정하면 된다.
