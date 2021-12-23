MapTalkie API использует SignalR для передачи сообщений от пользователей в реальном времени. SignalR Hub доступен по адресу `https://api.maptalkie.live/api/v1/_signalr/user`. Hub имеет следующие методы, которые можно вызвать через WebSocket.

* `ConfigureSubscription(Point northEast, Point southWest)` - устанавливает две точки (широта, долгота) - границы зоны, которую просматривает пользователь.
* `DisableSubscription()` - отключает получение событий о последних постах.
* `TrackPosts(long[] postIds)` - начинает следить за обновлениями в указанных постах
* `StopTrackingPosts()` - прекращает следить за обновлениями
* `SetActiveConversation(string? userId)` - устанавливает текущий разговор (беседу), используется для уведомления пользователя об удалении сообщений.

Тип данных `Point` сериализуется как JSON объект вида `{"lat": 12.34, "lon": -45.67}`

## Сообщений присылаемые клиентам

### `Engagement`
```json
{
  "id": "987654678909876567",
  "comments": 123,
  "likes": 43,
  "shares": 33,
  "location": {
    "lat": 0.0,
    "lon": 0.0
  }
}
```

### `Posts`
```json
{
  "posts": [
    {
      "id": "987654678909876567",
      "userId": "6Ya7X68jpEfvVV2fokEPB",
      "location": {"lat": 0.0, "lon": 0.0},
      "preview": "Hey! this is my new post, it's long though..."
    }
  ]
}
```

### `Dm` - личное сообщение
```json
{
   "id": "12345678901234",
   "text": "Hi, buddy!",
   "recipient": {
      "id": "6Ya7X68jpEfvVV2fokEPB",
      "userName": "User"
   },
   "sender": {
      "id": "2n8547yNY7yby76hHUiuh",
      "userName": "Some other user"
   }
}
```

### `DmDeleted` - сообщение удалено
```json
{
   "messageId": "987654678909876567",
   "recipientId": "6Ya7X68jpEfvVV2fokEPB"
}
```