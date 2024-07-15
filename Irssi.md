# 기본적인 사용법
* `irssi -n $(nickname)` 명령어로 일단 이름이 nickname인 상태인 irssi 클라이언트를 킨다.
* `irssi -c $(server ip) -w $(password) -p $(port) -n $(nickname) -h $(hostname)` 으로 한번에 다 설정된 상태로 클라이언트를 킬 수도 있음
* `irssi --help` 참고   
![image](https://github.com/user-attachments/assets/70aea821-685c-47dd-beb2-13c996f98553)

# 설정파일 위치
`~/.irssi`의 `config` 파일에 있다.
즉 `vim ~/.irssi/config` 명령어 실행  
![image](https://github.com/user-attachments/assets/514c61d0-1f82-4c79-87fa-450795758180)

설정파일의 settings 항목이 server가 저장해야하는 client항목이 되겠다.