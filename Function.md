# DRF 서버에 구현된 기능

1. [Websocket](#websocket)
2. [자동 로그인](#자동-로그인)

## Websocket

웹소켓을 사용하기 위해서 `channels` 모듈을 사용했고, 비동기로 구현하기 위해 `wsgi application`을 사용하지 않고 `asgi application`을 사용

```python
application = ProtocolTypeRouter(
    {
        "http": get_asgi_application(),
        "websocket":
            AllowedHostsOriginValidator(
                # WebSocketJWTAuthMiddleWare(
                URLRouter([re_path(r"chat/(?P<room_id>\w+)/$", ChatConsumer.as_asgi())])
                # )
            )
    }
)
```

채팅만 웹소켓을 사용하고 다른 Api들은 RestApi이므로 `ProtocolTypeRouter`를 사용하여 `websocket`과 `http`로 들어오는 요청을 분리,

`ws://localhost:8000/chat/{roomId}/` url을 통해 들어온 요청을 직접 만든 `ChatConsumer`에서 처리

```python
...
async def connect(self):
    room_id = self.scope["url_route"]["kwargs"]["room_id"]
    chat_room = await get_chat_room(room_id)
..
```

웹소켓을 통해 연결 요청이 들어오면 url에서 `room_id` 경로 파람을 추출하여 해당 채팅방이 존재하면 연결을 수락하고, 존재하지 않으면 연결을 거부하도록 처리

```python
...
async def receive(self, text_data=None, bytes_data=None):
    room_id = self.scope["url_route"]["kwargs"]["room_id"]
    user_message = await convert_message(text_data)
    add_res = await add_chat_history(room_id, user_message.content, 1)

    if not add_res:
        await self.close()
        return

    res = await ask_gpt(room_id, self.client)
    print(res)
    await self.send(res)
...
```

`recieve`함수를 통해 클라이언트가 웹 소켓에 데이터를 전송하면, 직접 만든 `add_chat_history` 함수를 통해 DB에 해당 메시지를 저장하고, `ask_gpt` 함수를 통해 ChatGPT에게 요청을 전송

## JWT 사용

장고에서 기본적으로 사용하는 세션 방식 또는 기본 Token 방식을 사용하지 않고, JWT 토큰을 사용하여 사용자 인증 처리

## 자동 로그인

`refresh token`을 이용해서 자동 로그인을 구현하기 위해서 refresh token을 받아 새로운 access token을 발급할수 있는 `TokenRefreshView`를 상속하여 다음과 같이 구현

```python
class AutoLoginAPI(TokenRefreshView):
    def dispatch(self, request, *args, **kwargs):
        response = super().dispatch(request, *args, **kwargs)

        # access_token 토큰 발급이 정상적으로 완료 되었을때
        if response.status_code == 200:
            access_token = response.data.get("access")

            # access_token를 검증하여 user_id를 추출
            user_id = AccessToken(access_token)["user_id"]
            user = get_object_or_404(MyUser, pk=user_id)

            # 유저 정보를 가져와서 직렬화
            user_data = UserInfoDto(user).data

            # response의 data를 벼경
            data = {"user": user_data, "access_token": access_token}
            response.data = data

        return response
```

`dispatch`함수를 오버라이드하여 응답을 보내기 전에 캐치하고, 새로 발급 받은 access token을 사용하여, `user_id`를 추출하고, 유저 정보를 가져와서 직렬화하여 새로운 access token과 함께 클라이언트에게 전송
