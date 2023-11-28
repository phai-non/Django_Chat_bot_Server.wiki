# Api 명세서

postman json 파일: [파일 보기](asset/DRF%20mini%20project.postman_collection.json)

다운로드: [파일 다운로드](https://github.com/UkiDelly/Django_Chat_bot_Server/files/13486973/DRF.mini.project.postman_collection.json)

## 계정

prefix : `/accounts`

| url           |    Method     | 로그인 여부 | Description                        | 비고                              |
| :------------ | :-----------: | :---------: | :--------------------------------- | :-------------------------------- |
| `/login`      |    `POST`     |      X      | 로그인                             |                                   |
| `/auto-login` |    `POST`     |      X      | `body`에 refresh 토큰을 입력해야함 |                                   |
| `/register`   |    `POST`     |      X      | 회원가입하기                       |                                   |
| `/refresh`    |    `POST`     |      X      | `body`에 refresh 토큰을 입력해야함 |                                   |
| `/myinfo`     | `GET`,`PATCH` |      O      | 유저 정보 수정                     | Auth 헤더에 JWT 토큰을 포함해야함 |

---

## 채팅

prefix : `/chat`

| url                             |           Method           | 로그인 여부 | Description                                        | 비고 |
| :------------------------------ | :------------------------: | :---------: | :------------------------------------------------- | :--- |
| `/`                             |        `GET`,`POST`        |      O      | 유저가 생성한 채팅방 목록을 조회, 생성             |      |
| `/{room_id}`                    |    `GET`,`PUT`,`DELETE`    |      O      | 유저가 생성한 채팅방 상세 데이터 조회, 수정, 삭제  |      |
| `{room_id}/history`             |           `GET`            |      O      | 해당 채팅방의 채팅 이력 조회                       |      |
| `/{room_id}/system`             |        `GET`,`POST`        |      O      | 해당 채팅방의 system model 목록을 조회, 생성       |      |
| `/{room_id}/system/{system_id}` | `GET`,`PUT`,`PUT`,`DELETE` |      O      | 해당 채팅방의 특정 system model을 조회, 수정, 삭제 |      |

## Websocket

url : `ws://localhost:8000/chat/{roomId}/`
