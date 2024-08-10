

| **파일** | **메소드**                      | **로깅 내용**                                             | **로깅 레벨**   |
|----------|--------------------------------|----------------------------------------------------------|----------------|
| `StorageService` | `selectAllStorage()`             | (없음)                                                   | (없음)         |
|          | `getStorage(String storageCode)` | (없음)                                                   | (없음)         |
|          | `addStorage(StorageDTO storageDTO)` | `창고 승인 요청 성공` 또는 `창소 승인 요청 실패`           | `info`         |
|          | `updateStorage(StorageDTO modifyStorage)` | `창고 승인 수정 성공` 또는 `창고 승인 수정 실패`         | `info`         |
|          | `softDeleteStorage(int storageCode)`  | (없음)                                                   | (없음)         |
| `StoreService` | `getStoreList()`                 | (없음)                                                   | (없음)         |
|          | `getStore(String storeCode)`     | (없음)                                                   | (없음)         |
|          | `addStore(StoreRegistDTO storeRegistDTO)` | (없음)                                                   | (없음)         |
|          | `softDeleteStore(int storeCode)` | (없음)                                                   | (없음)         |
|          | `updateStore(StoreDTO modifyStore)` | `점포 승인 수정 성공` 또는 `점포 승인 수정 실패`         | `info`         |
|          | `updateApi(List<StoreAPIDTO> storeDTO)` | (없음)                                                   | (없음)         |
| `WebSocketHandler` | `afterConnectionEstablished(WebSocketSession session)` | `새로운 세션 연결 성공: {userCode}` / `쿼리스트링으로 유저코드 담아야함!!` | `info` / `error` |
|          | `sendPingMessages()`             | `Error sending ping message: {error message}`            | `error`        |
|          | `handleTextMessage(WebSocketSession session, TextMessage message)` | `Received message: {message payload}` / `Handling CHAT_MESSAGE type` / `Broadcasted SOS alert to all users` | `info`        |
|          | `broadcastSOSAlert(JsonNode alertMessage)` | `Broadcasted SOS alert to all users`                     | `info`         |
|          | `afterConnectionClosed(WebSocketSession session, CloseStatus status)` | `Connection closed: {userCode}`                           | `info`         |
|          | `sendUserStatusUpdate(String userCode, String status)` | `Error sending user status update: {error message}`       | `error`        |
|          | `sendAllUserStatuses(WebSocketSession session)` | `Sending initial status to session: {response}` / `Error sending initial statuses: {error message}` | `info` / `error` |

