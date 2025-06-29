## 소개

## 클래스 다이어그램
- 초록색: inheritance
- 파란색: dependency
![Type Dependencies Diagram for GamePacketFactory and other elements](https://github.com/user-attachments/assets/9c010a40-339b-4ad0-8e1d-453437c08798)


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