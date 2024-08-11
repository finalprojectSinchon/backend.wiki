# 웹소켓 연결 상태 확인

## 상황
- 일반적인 정상 종료 시 웹소켓의 `onClose` 메소드를 통해 자동으로 연결이 끊어진다.
- 하지만 네트워크 연결 불안정 등의 상황에서는 서버가 상대방의 연결 상태를 알기 어려움.

## 해결 방법: Ping & Pong
서버는 주기적으로 사용자에게 Ping 메시지를 보내고 정상적으로 요청이 가는지 확인함.

## 코드 예시

```java
@Scheduled(fixedRate = 5000) // 5초마다 실행
public void sendPingMessages() {
    for (WebSocketSession session : userSessions.values()) {
        try {
            if (session.isOpen()) {
                PingMessage pingMessage = new PingMessage(ByteBuffer.wrap("Ping".getBytes()));
                session.sendMessage(pingMessage);
            }
        } catch (IOException e) {
            log.error("Error sending ping message: {}", e.getMessage());
            userSessions.remove(session.getId());
        }
    }
}
```

