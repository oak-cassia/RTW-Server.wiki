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
### 수정 확장에 열린 구조를 어떻게 설계해야 할까?
- TcpClient, PipeLines등 닷넷 구현을 사용하는 코드 존재
- 성능, 관리 목적으로 직접 소켓 관련 코드를 구현할 필요가 생긴다면 수정 및 확장에 용이해야할 필요성
- 방법:
  - AsyncAwaitServer에서 IServerListener 추가하여 구현체인 TcpServerListener만 TcpListener/TcpClient를 알게 함
  - 다른 클래스들은 IClient만 알면 됨
- 단번에 해결은 되지 않음
  - 지속적으로 책임의 범위를 고려하고 의존성을 생각
  - 무조건 책임을 분리하지 않고 본래 의도를 항상 의식
  - 클래스나 인터페이스의 실제 효과 평가
  - 예: ClientFactory로 TcpClient를 사용하는 IClient 구현체를 생성
    - TcpListener를 알고 있는 상황에서 TcpClient를 감출 필요 없음
    - IClient는 단순 래퍼 역할을 하여 생성 로직이 복잡하거나 수정될 여지가 없음
    - Listener의 역할을 하는 인터페이스를 만들어 의존하면 해당 구현체 이외에는 TcpListener/TcpClient에 의존할 필요가 없어짐