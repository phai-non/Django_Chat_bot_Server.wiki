# 프론트

목차

1. [로그인](#로그인)
2. [회원가입](#회원가입)
3.

## 로그인

### 화면

![로그인 페이지](asset/login_screen.png)

<!-- #### Flow

![로그인 플로우](asset/login_flow.png) -->

### 기능

#### 1. 이메일 형식 검증

```dart
bool validateEmail(String email) {
    return RegExp(r"^[a-zA-Z0-9.a-zA-Z0-9.!#$%&'*+-/=?^_`{|}~]+@[a-zA-Z0-9]+\.[a-zA-Z]+").hasMatch(email);
  }
```

정규식을 이용하여 이메일 형식을 검증하고, `Form`의 검증 메소드에 추가했습니다.

```dart
...
validator: (value) {
  if (value == null || value.isEmpty) return "이메일을 입력해주세요";
  final result = validateEmail(value);
  if (result) {
    return null;
  } else {
    return "이메일 형식이 맞지 않습니다.";
  }
}
...
```

그리고 로그인 버튼을 눌렀을때, `Form`을 검증하여, 통과하면 로그인 Api를 호출하고, 통과하지 못할시 에러 메시지를 노출시키도록 구현했습니다.

---

#### 2. 자동 로그인

로그인 페이지로 접속했을때, 로컬스토리지에서 `refresh token`을 읽어 자동 로그인 Api를 호출하도록 설계했습니다.

```dart
Future<UserModel> autoLogin() async {
  final refreshToken = await storage.read(key: "refresh_token");

  try {
    final res =
        await dio.post("${EndPoint.accounts.autoLogin}/", data: {"refresh": refreshToken});

    final loginResponse = AutoLoginResponse.fromJson(res.data);
    await storage.write(key: "access_token", value: loginResponse.accessToken);

    return loginResponse.user;
  } on DioException catch (e) {
    return UserModel.empty();
  }
}
```

`refreshToken` 변수는 nullable이기 때문에, `storage.read`으로 refresh token을 조회했을때 존재 하지 않으면 null이 됩니다.

이 상태에서 자동 로그인 api를 호출하면 `refresh`부분에 null이 들어오므로, 서버에서 400 BAD REQUEST를 전송합니다. 이때 예외가 발생하게 되는데 `catch`으로 예외가 발생하면 `UserModel.empty`를 반환, 즉 로그인 되지 않는 유저로, 현재 유저 상태 변경합니다. 하지만 refresh token이 존재하여 성공적으로 로그인하면, 유저의 상태는 `UserMode.data`로 변경됩니다.

이때 View에서 현 유저 상태를 바라보고 있는데,

```dart
final userState = ref.watch(userStateServiceProvider);
if (userState is AsyncData) {
  WidgetsBinding.instance.addPostFrameCallback((timeStamp) {
    context.go(MainScreen.routePath);
  });
```

유저 상태가 Data가 있는 상태로 변경되면, 감지하여 메인 페이지로 화면을 전환합니다.

---

## 회원가입

### 화면

![회원 가입](asset/register.png)
![회원 가입2](asset/register2.png)

### 기능

#### 1. 이메일 검증

로그인과 같은 이메일 검증 로직이 구현

#### 2. 비밀번호 숨기기/보이기

비밀번호를 숨기고,보여줄수 있는 버튼을 추가했습니다.

---

## 메인 페이지

### 화면

![메인](asset/main.png)

### 기능

#### 1. 로그아웃

화면 왼쪽 하단의 프로필 위젯은 현재 유저 상태를 참조하고 있습니다. 로그아웃 버튼을 누르면 현재 유저 상태를 파기 하고 로그인 화면으로 리다이렉트 시켜줍니다.

```dart
...
TextButton(
  onPressed: () {
  // 현재 유저 상태를 파기
  ref.invalidate(userStateServiceProvider);
  // 로그인 화면으로 이동
  context.go(LoginScreen.routePath);
}
)
...
```

#### 2. 채팅방 목록

화면 왼쪽의 채팅방 목록은 유저가 가지고 있는 모든 채팅방을 보여줍니다. 클릭했을때 오른쪽의 채팅방 상세의 상태를 클릭한 채팅방의 상태로 바꿔줍니다.

#### 3. 채팅방 상세

채팅방 상세는 메인 화면의 오른쪽에 크게 위치하고 있으며, 단 하나의 전역 상태만 가지고 있습니다.

처음 랜더링하면 채팅방 상세 상태는 다음과 같이 텅빈 상태로 초기화 됩니다.

```dart
@riverpod
class ChatRoomDetailStateNotifier extends _$ChatRoomDetailStateNotifier {
  @override
  FutureOr<ChatRoomDetailState> build() {
    return const ChatRoomDetailState.empty();
  }
...
}
```

화면에서 채팅방을 클릭하면 다음 함수가 실행됩니다.

```dart
@riverpod
class ChatRoomDetailStateNotifier extends _$ChatRoomDetailStateNotifier {

  ...

  ChatSocketState _socket = const ChatSocketState.init();

  FutureOr<void> getChatRoomDetail(int roomId) async {
    state = const AsyncLoading();
    final repo = ref.read(chatRepositoryProvider);

    final res = await repo.getChatRoomDetail(roomId);

    if (res == null) {
      state = const AsyncError(ChatRoomDetailState.error("오류가 발생했습니다."), StackTrace.empty);
    } else {
      _socket = ref.watch(chatSocketProvider(roomId));

      if (_socket is ChatSocketConnectedState) {
        (_socket as ChatSocketConnectedState).messages.listen((event) {
          addChat((event).content, role: Role.assistant);
        });
      }

      state = AsyncData(ChatRoomDetailState.data(
        chatRoom: res.chatRoom,
        systemPrompt: res.systemPrompt,
        chatHistory: res.chatHistory,
      ));
    }
  }

    Future<void> addChat(String message, {required Role role}) async {
    if (state.value is! ChatRoomDetailDataState) {
      return;
    }

    final oldState = state.value as ChatRoomDetailDataState;
    final newState = oldState.copyWith(chatHistory: [
      ...oldState.chatHistory,
      ChatHistoryModel(message: message, role: role, id: 0, createdAt: DateTime.now())
    ]);

    if (role == Role.user) {
      ref.read(chatSocketProvider(newState.chatRoom.id).notifier).send(message);
    }
    state = AsyncData(newState);
  }
  ...
}
```

이 함수는, `roomId`를 인자로 받아서 서버로 채팅방 상세 데이터를 가져오게 되고, 해당 채팅방의 `socket`을 열게 됩니다. 그리고 socket이 연결된 상태가 되면, socket에서 오는 `messages`를 Stream 형식으로 받아서, `addChat` 함수를 호출합니다.

`addChat`기능은 `Role`에 따라 다르게 동작합니다. 유저가 메시지를 입력하면 socket에 메시지를 전송하는 로직을 실행 및, 로컬에서 갖고 있는 채팅 내역에 해당 유저 메시지를 추가합니다. 반대로 웹소켓이 서버에서 데이터를 받을때 실행하는 `addChat`봇은 단순히 로컬 채팅내역에 메시지를 추가합니다.

또한 현재 socket이 연결 상태가 아니면 동작하지 않고, 로컬 state이니 새로고침하면 모든 데이터가 사라지지만, 새로 고침할때 채팅 상세 데이터를 다시 받아오니 계속 최신 데이터를 유지할수 있습니다.

#### 4. Socket

`WebSocket`은 채팅방 상세 상태와는 다르게 각 채팅방마다 독립적으로 생성됩니다. 즉, 채팅방 상세 상태의 데이터가 바뀌면 기존의 웹 소켓은 닫히고, 변경된 채팅방의 소켓이 새로이 만들어지고 연결되는 것입니다.

다음은 socket의 자세한 상태입니다.

```dart
@riverpod
class ChatSocket extends _$ChatSocket {
  @override
  ChatSocketState build(int roomId) {
    _socket = WebSocket(Uri.parse("ws://localhost:8000${EndPoint.webSocket.chatRoom(roomId)}/"));

    ref.onDispose(() => _socket.close());

    final userState = ref.watch(userStateServiceProvider);

    if (userState is! AsyncData) {
      _socket.close();
      return const ChatSocketState.init();
    }

    _socket.connection.listen((event) {
      if (event is Connected) {
        _logger.i("소켓에 연결되었습니다.");
      } else if (event is Connecting) {
        _logger.i("연결중입니다.");
      } else if (event is Error) {
        _logger.e(event);
      }
    });

    _socket.messages.listen((event) {
      print(event);
    });

    return ChatSocketState.connected(
        _socket.messages.map((event) => WebSocketRecieve(content: event as String)));
  }

  final Logger _logger = Logger();
  late final WebSocket _socket;

  void send(String message) {
    final convertedMessage = WebSocketSend(message: message);
    Logger().d(convertedMessage);
    _socket.send(convertedMessage.message);
  }
}
```

```dart
...
_socket = WebSocket(Uri.parse("ws://localhost:8000${EndPoint.webSocket.chatRoom(roomId)}/"));
..
```
위 코드는 새로운 소켓 연결을 생성하는 코드입니다. 이 상태가 생성될때 같이 생성이 되며, `ref.onDispose(()=> _socket.close())`를 사용하여 현재 소켓 상태가 파기되면 파기하기 전에 안전하게 웹소켓 연결을 끊어주는 로직입니다.

```dart
final userState = ref.watch(userStateServiceProvider);

if (userState is! AsyncData) {
  _socket.close();
  return const ChatSocketState.init();
}
```

위 로직은 현재 유저 상태를 참조하여, 현재 사용자가 로그인을 하지 않는 상황이라면 웹 소켓의 연결을 끊는 로직입니다.

웹소켓이 성공적으로 연결되면 `ChatSocketState.connected` 상태와 함께, Stream의 형태로 웹소켓으로 들어오는 데이터를 받을 수 있습니다.