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

## 문제 해결
### 수정 확장에 용이한 구조를 어떻게 설계해야 할까?
- TcpClient, PipeLines등 닷넷 구현을 사용하는 코드 존재
- 성능, 관리 목적으로 직접 소켓 관련 코드를 구현할 필요가 생긴다면 수정 및 확장에 용이해야할 필요성
- 방법:
  - AsyncAwaitServer에서 IServerListener 추가하여 구현체인 TcpServerListener만 TcpListener/TcpClient 의존
  - 다른 클래스들은 IClient만 알면 됨
- 단번에 해결은 되지 않고 평가와 수정의 반복
  - 목적과 의도에 부합하는지 평가
    - 본래 설정한 목적과 의도에 맞는 책임을 가져야 함
    - 의존성은 어디까지 가질 것인지
  - 인터페이스를 추가(분리)했을 때 실제 효과 평가
    - 예상한 효과를 내는지, 의존하는 클래스/인터페이스의 수가 오히려 늘어날 수 있음
    - 이런게 불필요한 추상화구나 깨달음

- 잘못된 추상화(또는 클래스 설계) 예: IClientFactory 구현체에서 TcpClient를 의존하게 하고 ServerListner는 IClientFactory에 의존
```csharp
    public async Task<IClient> AcceptClientAsync(CancellationToken token)
    {
        // token 취소 시 TaskCanceledException 발생
        TcpClient tcpClient = await _listener.AcceptTcpClientAsync(token);
        tcpClient.Client.SetSocketOption(SOCKET_OPTION_LEVEL, SOCKET_OPTION_NAME, true);

        return _clientFactory.CreateClient(tcpClient);
    }
```
  - ServerListener는 TcpListener를 알고 있는 상황에서 TcpClient를 감출 필요 없음 (심지어 의존하고 있음)
  - IClient는 단순 래퍼 역할을 하여 생성 로직이 복잡하거나 수정될 여지가 없음
  - Listener의 역할을 하는 인터페이스를 만들어 의존하면 해당 구현체 이외에는 TcpListener/TcpClient에 의존할 필요가 없어짐