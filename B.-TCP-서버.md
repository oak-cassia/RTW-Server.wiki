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
