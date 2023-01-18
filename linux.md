## UBUNTU 

#### ubuntu 20.04 이후 자동완성 기능이 disable 되어 있음
1) sudo vi /root/.bashrc

2) 파일이 열리면 "bash_completion"을 검색 혹은 맨 아래 줄로 이동합니다.                   
아래와 같이 주석되어 있는 부분을 볼 수 있습니다.

3) "#"을 지워 주석을 해제하고 저장합니다.

#### 자동 완성 기능 설치가 안되어 있는 경우,
```
sudo apt install bash-completion
```

#### vi link VIM
... to check that: type `ls  -l /usr/bin/vi`               
it's will give you `/usr/bin/vi -> /etc/alternatives/vi`             
then type `ls -l /etc/alternatives/vi` you will get `/etc/alternatives/vi -> /usr/bin/vim.basic`                     