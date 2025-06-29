## 소개

## 클래스 다이어그램
- 초록색: inheritance
- 파란색: dependency
![Type Dependencies Diagram for GamePacketFactory and other elements](https://github.com/user-attachments/assets/9c010a40-339b-4ad0-8e1d-453437c08798)

### 🏗️ 서버 아키텍처 계층
#### AsyncAwaitServer
- 역할: TCP 서버의 메인 엔트리 포인트
- 기능: 클라이언트 연결 수락, 서버 생명주기 관리
- 특징: 비동기 방식으로 다중 클라이언트 처리

#### TcpServerListener
- 역할: TCP 연결 리스너 구현체
- 기능: 지정된 IP/포트에서 클라이언트 연결 대기
- 인터페이스: IServerListener 구현

### 🔗 클라이언트 세션 관리
#### ClientSessionManager
- 역할: 모든 클라이언트 세션의 중앙 관리자
- 기능: 세션 생성/삭제, 세션 라이프사이클 관리
- 특징: ConcurrentDictionary를 사용한 스레드 안전한 세션 관리

#### ClientSession
- 역할: 개별 클라이언트와의 연결 세션
- 기능: 패킷 송수신, 인증 상태 관리, 연결 상태 추적
- 특징:
  - 파이프라인 기반 비동기 I/O
  - 송신 큐를 통한 효율적인 패킷 전송
  - 세션별 독립적인 취소 토큰

###📦 패킷 처리 시스템
#### GamePacketFactory
- 역할: 패킷 생성 팩토리
- 기능: 패킷 ID에 따른 적절한 패킷 객체 생성
- 지원 패킷: EchoMessage, CAuthToken, SAuthResult 등

#### GamePacketHandler
- 역할: 게임 로직 패킷 처리기
- 기능: 패킷 타입별 비즈니스 로직 실행
- 특징: 인증, 에코 메시지 등 게임 관련 패킷 처리

#### PacketSerializer
- 역할: 패킷 직렬화/역직렬화 담당
- 기능: 바이너리 데이터 ↔ 패킷 객체 변환
- 프로토콜: Protocol Buffers 기반 8바이트 헤더 구조

#### ProtoPacket
- 역할: Protocol Buffers 기반 패킷 구현체
- 기능: Google Protocol Buffers 메시지 래핑
- 특징: IMessage 페이로드를 캡슐화

### 🔧 인터페이스 계층
주요 인터페이스들:
- IPacketHandler: 패킷 처리 로직 정의
- IPacketFactory: 패킷 생성 로직 정의
- IPacketSerializer: 직렬화 로직 정의
- IClientSession: 클라이언트 세션 인터페이스
- IClientSessionManager: 세션 관리자 인터페이스

### AysncAwaitServer
클라이언트의 연결을 처리하는 비동기 서버
- 클라이언트 accept 후 clientsession 생성하여 Read 시작

```csharp
    public async Task Start(CancellationToken token)
    {
        _serverListener.Start(BACKLOG);
        _logger.LogInformation("Server started...");

        try
        {
            while (!token.IsCancellationRequested)
            {
                IClient client = await _serverListener.AcceptClientAsync(token);

                Interlocked.Increment(ref _acceptCount);

                _ = HandleClient(client, token);
            }

         // ...
```

### IClient
- 물리적/저수준
  - 바이트 단위 송/수신
  - Stream, Socket 랩핑
### IClientSession
- 논리적/고수준
  - 패킷 단위 송/수신
  - 연결이 끊길 때 까지 수신을 어떻게 할 것인가
  - 송신은 어떻게?
    - 모아서 한번에?
    - 호출시 즉시?

## 주요 기능

## 문제 해결 or 시행착오
### 수정 확장에 용이한 구조를 어떻게 설계해야 할까?
- AsyncAwaitServer(이하 서버)에 로직이 모두 몰려있어 수정시 전체 코드를 검토하는 비용 발생
- TcpClient, PipeLines등 닷넷 구현을 사용하는 코드 존재
  - 성능, 관리 목적으로 직접 커스텀 소켓을 사용할 수 있음 -> 수정에 견고한 코드 작성의 필요성

#### 1. IServerListener 도입
  - IServerListener가 서버가 클라이언트를 어떻게 받아들이는지에 대한 책임을 담당
  - 서버는 IServerListener에만 의존하므로, 구현체(TcpListener/TcpClient, 소켓, PipeLines 등) 변경 시 서버 쪽 코드를 수정할 필요 없음
    - 구현체인 TcpServerListener만 TcpListener/TcpClient 의존
  - 서버를 포함한 다른 클래스는 IClient만 의존
    - 세부 구현 감춤 (TcpClient를 사용했는지 Socket을 사용했는지)

> IClient factory가 필요할까?
> - IClient 객체 생성 과정이 복잡한가? X (단순 래퍼)
> - 추후 코드 수정 작업이 복잡해지는가? X (영향 없음)
> - TcpClient를 Socket으로 바꾼다면 factory만 수정할 수 있는가? X (Listener도 수정해야 함)
> - 그럼 ServerListener구현체가 TcpClient를 모르게 하면 되지 않나? TcpListener를 사용하고 있기 때문에 불가능, 하더라도 너무 과한 추상화가 됨
> - 위 이유로 factory 추상화가 불필요하다고 판단되어 factory 삭제함
> - 이름 또한 TcpServerListener로 변경
> - ![image](https://github.com/user-attachments/assets/fdb8a406-7929-44a7-86e1-ce4e1599ff39)

#### 고민: 클래스를 설계하는 방법
1. 목적과 의도
  - 이 인터페이스를 추가(또는 분리)함으로 무엇을 얻고 싶은가?
  - 나중에 실제 바뀌는 부분은 어디인가?
2. 의존성 분리의 정도
  - 너무 크게 잡으면 불필요한 추상화가 생김
  - 작게 잡으면 확장성이 떨어짐
  - 의존성을 무조건 없애기 보다는 어떤 것에 의존할지 생각
3. 목적 의도에 맞는지 평가
  - 코드 가독성이 올랐나?
  - 수정에 용이한가?
  - 의존성이 없어서 불편한 점이 있는가?
4. 반복
  - 단 번에 완벽한 설계는 어려운 것 같다...
  - 점진적으로 발전시키자