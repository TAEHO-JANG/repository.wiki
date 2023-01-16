- IPerf : 사용 가능한 네트워크 대역폭을 테스트 tool

- Prepare 
    - 서버 역할을 할 phone 이 필요함
    - 단말은 client 역할

- Program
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
