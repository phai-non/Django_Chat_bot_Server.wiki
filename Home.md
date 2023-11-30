# Django Restframework Mini Project

OpenAI Api를 활용하여 챗봇을 DRF으로 만드는 프로젝트

## 목차

1. [프로젝트 목표](#프로젝트-목표)
2. [기술 스택](#기술-스택)
3. [요구 사항](#요구사항)
4. [ERD](#ERD)
5. [WBS](#wbs)
6. [아키텍쳐](#아키텍처)
7. [폴더 구조](#폴더-구조)
8. [Api 명세서](#api-명세서)
9. [기능](#기능)
10. [프론트](#프론트)
11. [배포](#배포)
12. [이슈](#이슈)

## 프로젝트 목표

- OpenAi Api과 서버를 연결
- Websocket을 통해 서버와 실시간으로 통신
- RestAPI로 DRF 서버와 통신

## 기술 스택

- FrontEnd

<img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=Dart&logoColor=white"/>
<img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=Flutter&logoColor=white">
<img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black"/>

- BackEnd

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=Python&logoColor=white"/>
<img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=Django&logoColor=white">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=MySQL&logoColor=white">
<img src="https://img.shields.io/badge/WebSocket-E6452F?style=flat-square&logo=Websockets&logoColor=white">
<img src="https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=Postman&logoColor=white"/>
<img src="https://img.shields.io/badge/Amazon AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white"/>

## 요구사항

1. DRF으로 구현
2. 회원 가입 구현
3. 로그인 구현
4. OpenAi Api를 DRF 서버와 연결
5. 채팅 기능 구현
   1. 로그인한 유저만 채팅 가능
   2. 유저당 하루 5번의 요청만 가능
   3. 채팅을 DB에 저장
   4. 채팅 내역 조회 가능
   5. 본인의 채팅 내용만 조회 가능

## ERD

![ERD](asset/ERD.png)

- **User**

email 또는 google 소셜 로그인으로 가입했는지를 구분하기 위해 `SocialType` enum을 지정, 코드상에는 다음과 같이 구현

```python
class MyUser(models.Model):
  ...
  class SocialType(models.TextChoices):
    EMAIL = "email"
    GOOGLE = "google"

  social_type = models.CharField(max_length=10, choices=SocialType.choices, default=SocialType.EMAIL)

  ...
```

기본값으로 `EMAIL`을 지정하고, 하루 가능한 채팅 횟수를 제한하기 위해 `count` 컬럼을 추가

- **SytemPrompt**

유저가 채팅방마다 원하는 대답을 얻을 수 있도록 `SystemModel`을 `ChatHistory`테이블과 분리, `ChatRoom`은 여러개의 `SystemPrompt`를 가질수 있다.

- **ChatHistory**

유저와 ChatGPT가 나눈 대화 내용을 저장하는 테이블로, `Role`이라는 enum을 만들어서 유저의 대화와 ChatGPT의 대화를 구분, 코드로는 다음과 같이 구현

```python
class ChatHistory(BaseTime):
  ...
    class Role(models.IntegerChoices):
        USER = 1
        ASSISTANT = 2
    role = models.IntegerField(choices=Role.choices)
  ...
```

---

## WBS

> https://github.com/users/UkiDelly/projects/3/views/2

![WBS](asset/WBS.png)

---

## 아키텍처

![아키텍처](asset/DRF%20mini%20Project.webp```%20%20-->%20%20```DRF%20mini%20Project.webp)

---

### 폴더 구조

```
├── README.md
├── accounts
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── chat
│   ├── admin.py
│   ├── apps.py
│   ├── consumers.py
│   ├── models.py
│   ├── serializers.py
│   ├── tests.py
│   ├── urls.py
│   ├── utils.py
│   └── views.py
├── chatbot
│   ├── asgi.py
│   ├── cron.py
│   ├── jwt_middle_ware.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── .env
├── manage.py
├── open_ai
│   ├── models.py
│   └── openai_setting.py
└── requirements.txt
```

Open Ai과 관련된 기능은 app으로 등록하지 않고 디렉토리를 따로 만들어 관리

해당 폴더에는 직접 정의한 `MyOpenAiClient` 클래스가 존재하고, 이를 통해 OpenAi과 통신

---

## Api 명세서

Api 명세서: [[Api 명세서|Api]]

## 기능

서버 기능 구현 : [[기능|Function]]

## 프론트

프론트 기능 구현: [[프론트 기능 구현|Front]]

### 배포

서버 배포 URL : http://43.202.236.178:8080 <br>
프론트 배포 URL : ...

### 이슈

[[이슈 및 해결|Issue]]
