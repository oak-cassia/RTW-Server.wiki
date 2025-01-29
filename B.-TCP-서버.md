## 소개

## 클래스 다이어그램
- 노란색: injection
- 파란색: dependency
![interface_architecture](https://github.com/user-attachments/assets/f42c2a64-7c48-44f7-a98f-04f4973986c6)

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
- TcpClient을 Socket으로 변경할 것을 염두한 클래스
- TcpClient로 간편하게 구현 후 필요한 경우 Socket으로 전환

### IClientSession
- IClient의 연결과 패킷 송/수신에 대한 책임

## 주요 기능

## 문제 해결
### 수정 확장에 열린 구조를 어떻게 설계해야 할까?
- TcpClient, PipeLines등 닷넷 구현을 사용하는 코드 존재
- 성능, 관리 목적으로 직접 소켓 관련 코드를 구현할 필요가 생긴다면 수정 및 확장에 용이해야할 필요성
