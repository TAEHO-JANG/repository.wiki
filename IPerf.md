- IPerf : 사용 가능한 네트워크 대역폭을 테스트 tool

- Prepare 
    - 데이터를 받는 역할 : server : phone 이 필요함
    - 데이터를 보내는 역할 : client : 단

- Program
    - https://iperf.fr/iperf-download.php
    - AOS : magicIPerf(google app store에 없음, [google drive](https://drive.google.com/file/d/1a3a2Y6SqocUqcVmRW89BPyLzpOEewoej/view?usp=share_link))
        - HE.net-Network Tools 사용

- Example
    - Server cmd : 
        - -c 192.169.42.1 -u -i 1
    - Client cmd : 
        - iperf -c 192.168.42.5 -u -b30M -i1 -t 10
        - iperf -c 192.168.42.2 -u -b40M -i1 -t 30
        - 위 cmd와 같이 bandwidth를 조절하여 lost % 기록 함
        - 대략 QHD 영상 BITRATE 가 10Mb ~ 12Mb 로 2~3 배 가량으로 측정 함

- Reference
    - [Dell 기술 자료 문서](https://www.dell.com/support/kbdoc/ko-kr/000139427/iperf%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EC%97%AC-%EC%82%AC%EC%9A%A9-%EA%B0%80%EB%8A%A5%ED%95%9C-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EB%8C%80%EC%97%AD%ED%8F%AD%EC%9D%84-%ED%85%8C%EC%8A%A4%ED%8A%B8%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95)