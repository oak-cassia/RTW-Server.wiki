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
- 논리적 작업을 제외한 송/수신 자체에 대한 책임
  - 송신은 어떻게
  - 수신은 어떻게
### IClientSession
- 패킷 송/수신에 프로토콜에 대한 논리적 책임
  - 헤더 처리
  - 연결이 끊길 때 까지 수신을 어떻게 할 것인가
  - 송신은 어떻게?
    - 모아서 한번에?
    - 호출시 즉시?

## 주요 기능

## 문제 해결
### 수정 확장에 열린 구조를 어떻게 설계해야 할까?
- TcpClient, PipeLines등 닷넷 구현을 사용하는 코드 존재
- 성능, 관리 목적으로 직접 소켓 관련 코드를 구현할 필요가 생긴다면 수정 및 확장에 용이해야할 필요성
