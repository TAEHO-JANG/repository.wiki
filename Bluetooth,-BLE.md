## 용어
- Master/slave
    - bluetooth 4.0 이전부터 사용하던 용어 (bluetooth classic 에서 사용 됨)
    - classic은 방식은 Master가 주변 Slave에게 요청을 날리고 슬레이브가 그에 응답한 뒤 페어링을 시도
    - 아래 그림은 classic 버전, pairing 과
![image](https://user-images.githubusercontent.com/12092096/193742186-d943c72f-f3da-4070-8f0f-bef22a1e38d5.png)

- Central/Peripheral
    - Central : 다른 디바이스의 Advertise 신호를 주기적으로 스캔하다가, 연결을 요청 (smartphone/tablet/PC)
    - Peripheral : 연결하기 위한 Advertise 신호를 주기적으로 보내다가, Central 디바이스가 연결 요청을 보내면, 이를 수락해 연결 (BGMxxx module or EFR32 device)
    - [Selicon labs 설명자료](https://docs.silabs.com/bluetooth/3.2/general/connections/central-and-peripheral-roles)

- GATT Server/Client
    - GATT 서버 - 데이터를 로컬에 저장하고 원격 GATT 클라이언트에 데이터 액세스 방법을 제공하는 장치
    - GATT 클라이언트 - 읽기, 쓰기, 알림 또는 표시 작업을 통해 원격 GATT 서버의 데이터에 액세스하는 장치

- 요약
    - Device : Slave = Peripheral ≒ (GATT)Server
    - smart-phone : Master = Central ≒ (GATT)Client
    - [Selicon labs 자료](https://community.silabs.com/s/article/ble-master-slave-gatt-client-server-and-data-rx-tx-basics?language=en_US)


### Stack
- Classic Stack             
![image](https://user-images.githubusercontent.com/12092096/193758253-98307da0-c896-4500-9a47-452ceed8ad32.png) 

※ Bluetooth Stack 은 특별하게 OSI 7 Layer를 모두 정의                

    - Baseband
        - 물리적 링크 담당
        - 블루투스 장치 간의 전송 주파수와 클럭을 동기화하기 위한 검색 및 페이징 기능 제공
        - Audio 는 L2CAP 와 같이 다른 레이어를 통하지 않고 직접 전송

    - Link Manager
        - Bluetooth 기기 간의 링크 설정 및 연결을 위한 인증, 암오화, 패킷, 크기 제어와 블루투스 모드와 연결 상태 제어를 담당
        - 데이터 링크 계층의 작업을 담당

    - HCI (Host Contrller Interface)
        - Bluetooth 모듈을 이해할 수 있는 표준 포맷으로 
          데이터를 만들어 보내주면 표준 패킷으로 만들어 전송하도록 도와주는 계층
        - 데이터 계층에서 하드웨어와 소프트웨어의 모듈을 분리하는 기준을 제시
        - 데이터 링크 계층에서 다른 회사의 하드웨어 모듈을 사용하더라도 표준적으로 통신이 가능

    - L2CAP(Logicl Link Control Adaptation Protocol)
        - 전송 계층에서 TCP 와 비슷한 역할
        - 데이터 송/수신을 담당
        - 최대 64K 바이트 패킷 전송
        - HCI 에 큰 데이터를 작은 조각으로 잘라 전달하는 역할 
        - 연결 확정 시 Qos 정보를 블루투스 기기 사이에 전달하는 역할 담당

    - SDP(Service Discovery Protocol)
        - Bluetooth 의 서비스 기능을 담당, master/slave 의 기능을 모두 가짐
        - Bluetooth 기기가 가지고 있는 서비스(블루투스 기기)에 관한 테이블 정보를 가짐
        - 클라이언트 요청시 필요한 답변을 제공
        - 요청과 응답구조로 이루어짐
        - 세션 계층을 의미
        - Hand Shaking 이 가능한지를 판단

    - RFCOMM
        - GSM 단말기의 멀티플렉서를 위해 만들어진 RS-232 의 시리얼 포트를 에뮬레이션하는 역할
        - 동시에 60개의 포트를 열 수 있는 다중 에뮬레이션을 지원
        - 다중 시리얼 포트 사용 가능
        - UUID : 고유 통신 종류의 ID,

- BLE Stack           
![image](https://user-images.githubusercontent.com/12092096/193758173-f3222b4e-d291-4c43-b5e7-46c15e97e863.png)


- GATT 란?
    - data의 format 및 전당에 대해 정의 (data layer)
    - GAP (Generic Access Profile)
        - 최상위 Control Layer
        - 서로 다른 제조사가 만든 BLE 디바이스들끼리 서로 호환되어 통신할 수 있도록 프레임워크를 제공               
          Advertising/Scanning 단계부터 Connection 이 완료되어             
          데이터 통신을 위한 준비가 끝날 때까지 BLE 장치가 취해야 할 Action 과 State 들을 정의          
          GAP 에서는 BLE 장치가 서로 연동할 때 다음과 같은 5가지 관점으로 접근하여 각 관점에서 어떤 일을 해야 하는지 정의              
          (Role, Mode, Procedure, Security, Additional GAP Data Formats)


