## 소개

## 클래스 다이어그램
- 노란색: injection
- 파란색: dependency
![sot](https://github.com/user-attachments/assets/42e86f4a-3dab-4163-aab1-e454b9b9e8ec)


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
  - 성능, 관리 목적으로 직접 커스텀 소켓을 사용할 수 있음 -> 수정 및 확장에 좋은 코드 작성의 필요성 대두

#### 1. IServerListener 도입
  - IServerListener가 서버가 클라이언트를 어떻게 받아들이는지에 대한 책임을 담당
  - 서버는 IServerListener에만 의존하므로, 구체 기술(TcpListener/TcpClient, 소켓, PipeLines 등) 변경 시 서버 쪽 코드를 수정할 필요 없음
    - 구현체인 TcpServerListener만 TcpListener/TcpClient 의존
  - 서버를 포함한 다른 클래스는 IClient만 의존
    - 세부 구현 감춤 (TcpClient를 사용했는지 Socket을 사용했는지)

> IClient factory가 필요할까?
> - IClient 객체 생성 과정이 복잡한가? X (단순 래퍼)
> - 추후 코드 수정 작업이 복잡해지는가? X (영향 없음)
> - Socket으로 바꾼다면 factory만 수정할 수 있는가? X (Listener도 수정해야 함)
> - 위 이유로 factory 추상화가 불필요하다고 판단되어 factory 삭제함


- 잘못된 추상화:
```csharp
    public async Task<IClient> AcceptClientAsync(CancellationToken token)
    {
        // token 취소 시 TaskCanceledException 발생
        TcpClient tcpClient = await _listener.AcceptTcpClientAsync(token);
        tcpClient.Client.SetSocketOption(SOCKET_OPTION_LEVEL, SOCKET_OPTION_NAME, true);

        return _clientFactory.CreateClient(tcpClient);
    }
```

#### 성장 포인트: 클래스를 설계하는 방법
- 단번에 해결은 되지 않고 평가와 수정의 반복
  - 목적과 의도에 부합하는지 평가
    - 본래 설정한 목적과 의도에 맞는 책임을 가져야 함
    - 의존성은 어디까지 가질 것인지
  - 인터페이스를 추가(분리)했을 때 실제 효과 평가
    - 예상한 효과를 내는지, 의미가 없는 추상화인지