
### ifconfig cmd 
sudo apt install net-tools

### samba 설치
#### 설치 전 system update
```
sudo apt update
```

#### samba 설치
```
sudo apt install samba
```

#### ubuntu 방화벽 허용
```
sudo ufw allow samba
```

#### 현 user에 samba group 추가
```
sudo usermod -aG sambashare $USER
```

#### password 설정
```
sudo smbpasswd -a $USER
```

#### 공유 폴더 생성
- ubuntu 탐색기 열어서 폴더 생성
- 우클릭 - 속성 - 로컬 네트워크 공유
    - 이 폴더 공유, 다른 사용자 허용 선택
