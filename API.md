# Общие сведения

> Адрес текущей версии API: https://notify.events/api/v1

В нашем API мы используем JSON-pure-подобную спецификацию, отличительной особенностью которой является то, что все запросы производятся посредством HTTP метода POST, а все основные данные передаются в теле запроса, в формате JSON.  

Основными сущностями, которыми мы оперируем в данной документации являются `Каналы`, `Источники` и `Получатели`. Более подробную информацию об этих сущностях и их взаимосвязи, вы можете найти в нашей Wiki, в разделе [Знакомство с Notify.Events](https://notify.events/ru/wiki/get-started/notify-events-overview)


# Авторизация

Авторизация на уровне API происходит при помощи Bearer токена, который необходимо передавать в заголовке `Authorization` для каждого запроса:

> Authorization: Bearer &lt;token&gt;


# Коды и форматы ответов

В случае успешной обработки запроса, сервер отдаст `200` код ответа и вернёт вам данные в формате JSON.

В случае отсутствия авторизации или некорректного авторизационного токена, сервер отдаст `401` код ответа.

В случае некорректного запроса к API, вы получите `422` код ответа, а так же информацию о том, какие поля вызвали ошибку валидации и по какой причине. 

#### Пример ответа
```json
[
  {
    "field": "title",
    "message": "Title cannot be blank."
  },
  {
    "field": "group",
    "message": "Group must be a string."
  }
]
```


# Каналы

В данном разделе описаны методы управления каналами.

## Список
> POST [/channels](https://notify.events/api/v1/channels)

Возвращает список ваших каналов и их параметров, с возможностью пагинации.

### Тело запроса

| Имя      | Тип     | Обязательный | Описание                         |
| -------- | ------- | ------------ | -------------------------------- |
| `limit`  | integer | -            | Количество запрашиваемых записей |
| `offset` | integer | -            | Смещение от начала               |

#### Пример ответа
```json
{
  "total": 2,
  "items": [
    {
      "id": 500,
      "title": "My first channel",
      "group": null,
      "created_at": 1622505600,
      "updated_at": 1622506200
    },
    {
      "id": 501,
      "title": "My second channel",
      "group": "Experimental",
      "created_at": 1622505600,
      "updated_at": 1622505600
    }
  ]
}
```

## Создание
> POST [/channel/create](https://notify.events/api/v1/channel/create)

Позволяет создать канал.

### Тело запроса

| Имя                | Тип         | Обязательный | Описание                     |
| ------------------ | ----------- | ------------ | ---------------------------- |
| `title`            | string      | +            | Название канала |
| `group`            | string      | -            | Группа канала |
| `public_subscribe` | boolean     | -            | Флаг разрешения публичной подписки |
| `payment_chats`    | string[]    | -            | Набор подписок с дополнительной оплатой, доступных в рамках канала |
| `chat_auths`       | chat_auth[] | -            | Набор подписок через интеграции, доступных в рамках канала |

### Поля объекта `chat_auth`

| Имя             | Тип     | Обязательный | Описание                     |
| --------------- | ------- | ------------ | ---------------------------- |
| `chat_sn`       | string  | +            | Системное имя чата |
| `chat_auth_id`  | integer | +            | Идентификатор интеграции |

#### Пример запроса
```json
{
  "title": "My first channel",
  "group": "Experimental",
  "public_subscribe": 0,
  "payment_chats": ["sms", "line"],
  "chat_auths": [
    {
      "chat_sn": "twilio",
      "chat_auth_id": 100
    }
  ]
}
```

#### Пример ответа
```json
{
  "id": 500,
  "title": "My first channel",
  "group": "Experimental",
  "token": "xxxxxxxx",
  "public_subscribe": 0,
  "payment_chats": ["sms", "line"],
  "chat_auths": [
    {
      "chat_sn": "twilio",
      "chat_auth_id": 100
    }
  ],
  "created_at": 1622505600,
  "updated_at": 1622505600
}
```

## Просмотр
> POST [/channel/<channel_id>](https://notify.events/api/v1/channel/<channel_id>)

Возвращает параметры указанного канала.

### Параметры в URL

| Имя           | Тип      | Обязательный | Описание             |
| ------------- | -------- | ------------ | -------------------- |
| `channel_id`  | integer  | +            | Идентификатор канала |

#### Пример ответа
```json
{
  "id": 500,
  "title": "My first channel",
  "group": "Experimental",
  "token": "xxxxxxxx",
  "public_subscribe": 0,
  "payment_chats": ["sms"],
  "chat_auths": [
    {
      "chat_sn": "twilio",
      "chat_auth_id": 100
    }
  ],
  "created_at": 1622505600,
  "updated_at": 1622505600
}
```

## Изменение
> POST [/channel/<channel_id>/update](https://notify.events/api/v1/channel/<channel_id>/update)

Позволяет изменить параметры указанного канала.

### Параметры в URL

| Имя           | Тип      | Обязательный | Описание             |
| ------------- | -------- | ------------ | -------------------- |
| `channel_id`  | integer  | +            | Идентификатор канала |


### Тело запроса

| Имя                | Тип         | Обязательный | Описание                                                          |
| ------------------ | ----------- | ------------ | ----------------------------------------------------------------- |
| `title`            | string      | +            | Название канала                                                   |
| `group`            | string      | -            | Группа канала                                                     |
| `public_subscribe` | boolean     | -            | Флаг разрешения публичной подписки                                 |
| `payment_chats`    | string[]    | -            | Набор подписок с дополнительной оплатой, доступных в рамках чата |
| `chat_auths`       | chat_auth[] | -            | Набор подписок через интеграции, доступных в рамках чата         |

### Поля объекта `chat_auth`

| Имя            | Тип     | Обязательный | Описание                          |
| -------------- | ------- | ------------ | --------------------------------- |
| `chat_sn`      | string  | +            | Системное имя чата                |
| `chat_auth_id` | integer | +            | Идентификатор интеграции          |

#### Пример запроса
```json
{
  "group": null,
  "payment_chats": ["line"]
}
```

#### Пример ответа
```json
{
  "id": 500,
  "title": "My first channel",
  "group": null,
  "token": "xxxxxxxx",
  "public_subscribe": 0,
  "payment_chats": ["line"],
  "chat_auths": [
    {
      "chat_sn": "twilio",
      "chat_auth_id": 100
    }
  ],
  "created_at": 1622505600,
  "updated_at": 1622506200
}
```

## Удаление
> POST [/channel/<channel_id>/delete](https://notify.events/api/v1/channel/<channel_id>/delete)

Позволяет удалить указанный канал.

### Параметры в URL

| Имя           | Тип      | Обязательный | Описание             |
| ------------- | -------- | ------------ | -------------------- |
| `channel_id`  | integer  | +            | Идентификатор канала |


# Источники канала

В данном разделе описаны методы управления источниками на канале.

## Список
> POST [/channel/<channel_id>/sources](https://notify.events/api/v1/channel/<channel_id>/sources)

Возвращает список источников на указанном канале, с возможностью пагинации.

### Параметры в URL

| Имя           | Тип      | Обязательный | Описание             |
| ------------- | -------- | ------------ | -------------------- |
| `channel_id`  | integer  | +            | Идентификатор канала |

### Тело запроса

| Имя      | Тип     | Обязательный | Описание                         |
| -------- | ------- | ------------ | -------------------------------- |
| `limit`  | integer | -            | Количество запрашиваемых записей |
| `offset` | integer | -            | Смещение от начала               |

#### Пример ответа
```json
{
  "total": 2,
  "items": [
    {
      "id": 700,
      "source_sn": "incoming-webhook",
      "source_icon_url": "https://notify.events/source/14/icon",
      "title": "My Webhook",
      "created_at": 1622505600,
      "updated_at": 1622505600
    },
    {
      "id": 701,
      "source_sn": "wordpress",
      "source_icon_url": "https://notify.events/source/79/icon",
      "title": "Shop orders",
      "created_at": 1622505600,
      "updated_at": 1622505600
    }
  ]
}
```

## Создание
> POST [/channel/<channel_id>/source/create](https://notify.events/api/v1/channel/<channel_id>/source/create)

Позволяет создать источник на канале.

### Параметры в URL

| Имя           | Тип      | Обязательный | Описание             |
| ------------- | -------- | ------------ | -------------------- |
| `channel_id`  | integer  | +            | Идентификатор канала |

### Тело запроса

| Имя         | Тип         | Обязательный | Описание                     |
| ----------- | ----------- | ------------ | ---------------------------- |
| `source_sn` | string      | +            | Системное имя источника |
| `title`     | string      | -            | Название источника |

#### Пример запроса
```json
{
  "title": "My Webhook",
  "source_sn": "incoming-webhook"
}
```

#### Пример ответа
```json
{
  "id": 700,
  "source_sn": "incoming-webhook",
  "source_icon_url": "https://notify.events/source/14/icon",
  "title": "My Webhook",
  "webhook_token": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "webhook_url": "https://notify.events/api/v1/channel/source/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx/execute",
  "instruction": "<HTML formatted description>",
  "created_at": 1622505600,
  "updated_at": 1622505600
}
```

## Просмотр
> POST [/channel/source/<channel_source_id>](https://notify.events/api/v1/channel/source/<channel_source_id>)

Возвращает параметры указанного источника.

### Параметры в URL

| Имя                  | Тип      | Обязательный | Описание                          |
| -------------------- | -------- | ------------ | --------------------------------- |
| `channel_source_id`  | integer  | +            | Идентификатор источника на канале |

#### Пример ответа
```json
{
  "id": 700,
  "source_sn": "incoming-webhook",
  "source_icon_url": "https://notify.events/source/14/icon",
  "title": "My Webhook",
  "webhook_token": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "webhook_url": "https://notify.events/api/v1/channel/source/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx/execute",
  "instruction": "<HTML formatted description>",
  "created_at": 1622505600,
  "updated_at": 1622505600
}
```

## Изменение
> POST [/channel/source/<channel_source_id>/update](https://notify.events/api/v1/channel/source/<channel_source_id>/update)

Позволяет изменить параметры указанного источника.

### Параметры в URL

| Имя                  | Тип      | Обязательный | Описание                          |
| -------------------- | -------- | ------------ | --------------------------------- |
| `channel_source_id`  | integer  | +            | Идентификатор источника на канале |

### Тело запроса

| Имя         | Тип         | Обязательный | Описание                     |
| ----------- | ----------- | ------------ | ---------------------------- |
| `title`     | string      | +            | Название источника |

#### Пример запроса
```json
{
  "title": "My Special Webhook"
}
```

#### Пример ответа
```json
{
  "id": 700,
  "source_sn": "incoming-webhook",
  "source_icon_url": "https://notify.events/source/14/icon",
  "title": "My Special Webhook",
  "webhook_token": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "webhook_url": "https://notify.events/api/v1/channel/source/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx/execute",
  "instruction": "<HTML formatted description>",
  "created_at": 1622505600,
  "updated_at": 1622506200
}
```

## Удаление
> POST [/channel/source/<channel_source_id>/delete](https://notify.events/api/v1/channel/source/<channel_source_id>/delete)

Позволяет удалить указанный источник с канала.

### Параметры в URL

| Имя                  | Тип      | Обязательный | Описание                          |
| -------------------- | -------- | ------------ | --------------------------------- |
| `channel_source_id`  | integer  | +            | Идентификатор источника на канале |


# Получатели канала

В данном разделе описаны методы управления получателями на канале.

## Список
> POST [/channel/<channel_id>/chats](https://notify.events/api/v1/channel/<channel_id>/chats)

Возвращает список получателей на указанном канале, с возможностью пагинации.

### Параметры в URL

| Имя           | Тип      | Обязательный | Описание             |
| ------------- | -------- | ------------ | -------------------- |
| `channel_id`  | integer  | +            | Идентификатор канала |

### Тело запроса

| Имя      | Тип     | Обязательный | Описание                         |
| -------- | ------- | ------------ | -------------------------------- |
| `limit`  | integer | -            | Количество запрашиваемых записей |
| `offset` | integer | -            | Смещение от начала               |

#### Пример ответа
```json
{
  "total": 2,
  "items": [
    {
      "id": 800,
      "chat_sn": "telegram_custom",
      "chat_icon_url": "/img/icons/chats/telegram_custom.svg",
      "chat_auth_id": 100,
      "title": "Mr. Smith",
      "is_group": 0,
      "enabled": 1,
      "created_at": 1622505600,
      "updated_at": 1622505600
    },
    {
      "id": 801,
      "chat_sn": "viber_custom",
      "chat_icon_url": "/img/icons/chats/viber_custom.svg",
      "chat_auth_id": 101,
      "title": "Mrs. Smith",
      "is_group": 0,
      "enabled": 1,
      "created_at": 1622505600,
      "updated_at": 1622505600
    }
  ]
}
```

## Создание
> POST [/channel/<channel_id>/chat/create](https://notify.events/api/v1/channel/<channel_id>/chat/create)

Позволяет подписать получателя на канал, используя различные каналы связи.

### Параметры в URL

| Имя           | Тип      | Обязательный | Описание             |
| ------------- | -------- | ------------ | -------------------- |
| `channel_id`  | integer  | +            | Идентификатор канала |

### Тело запроса

| Имя            | Тип      | Обязательный | Описание                     |
| -------------- | -------- | ------------ | ---------------------------- |
| `chat_sn`      | string   | +            | Системное имя чата           |
| `chat_auth_id` | integer  | +            | Идентификатор интеграции     |
| `client`       | client   | +            | Параметры клиента            |
| `level`        | string[] | -            | Уровни                       |
| `priority`     | string[] | -            | Приоритеты                   |

### Поля объекта `client`

Поля объекта Client зависят от типа чата (chat_sn).

#### Client для chat_sn = `email_custom`

| Имя     | Тип    | Обязательный | Описание         |
| ------- | ------ | ------------ | ---------------- |
| `email` | string | +            | Email получателя |

#### Client для chat_sn = `telegram_custom`

| Имя       | Тип    | Обязательный | Описание                      |
| --------- | ------ | ------------ | ----------------------------- |
| `chat_id` | string | +            | Идентификатор чата получателя |

#### Пример запроса
```json
{
  "chat_auth_id": 100,
  "chat_sn": "telegram_custom",
  "client": {
    "chat_id": "xxxxxxxxx"
  },
  "level": ["verbose"],
  "priority": ["lowest", "high"]
}
```

#### Пример ответа
```json
{
  "id": 1000,
  "chat_sn": "telegram_custom",
  "chat_icon_url": "/img/icons/chats/telegram_custom.svg",
  "chat_auth_id": 100,
  "title": "Mr. Smith",
  "is_group": 0,
  "enabled": 1,
  "priority": [
    "lowest",
    "high"
  ],
  "level": [
    "verbose"
  ],
  "created_at": 1622505600,
  "updated_at": 1622505600
}
```

## Просмотр
> POST [/channel/chat/<channel_chat_id>](https://notify.events/api/v1/channel/chat/<channel_chat_id>)

Возвращает параметры указанного получателя.

### Параметры в URL

| Имя                | Тип      | Обязательный | Описание                           |
| ------------------ | -------- | ------------ | ---------------------------------- |
| `channel_chat_id`  | integer  | +            | Идентификатор получателя на канале |

#### Пример ответа
```json
{
  "id": 800,
  "chat_sn": "telegram_custom",
  "chat_icon_url": "/img/icons/chats/telegram_custom.svg",
  "chat_auth_id": 100,
  "title": "Mr. Smith",
  "is_group": 0,
  "enabled": 1,
  "priority": [
    "lowest",
    "high"
  ],
  "level": [
    "verbose"
  ],
  "work_time": null,
  "delay": 0,
  "created_at": 1622505600,
  "updated_at": 1622505600
}
```

## Изменение
> POST [/channel/chat/<channel_chat_id>/update](https://notify.events/api/v1/channel/chat/<channel_chat_id>/update)

Позволяет изменить параметры для указанного получателя.

### Параметры в URL

| Имя                | Тип      | Обязательный | Описание                           |
| ------------------ | -------- | ------------ | ---------------------------------- |
| `channel_chat_id`  | integer  | +            | Идентификатор получателя на канале |

### Тело запроса

| Имя            | Тип      | Обязательный | Описание                     |
| -------------- | -------- | ------------ | ---------------------------- |
| `client`       | client   | -            | Параметры клиента            |
| `level`        | string[] | -            | Уровни                       |
| `priority`     | string[] | -            | Приоритеты                   |

### Поля объекта `client`

Поля объекта Client зависят от типа чата (chat_sn).

#### Client для chat_sn = `email_custom`

| Имя     | Тип    | Обязательный | Описание         |
| ------- | ------ | ------------ | ---------------- |
| `email` | string | +            | Email получателя |

#### Client для chat_sn = `telegram_custom`

| Имя       | Тип    | Обязательный | Описание                      |
| --------- | ------ | ------------ | ----------------------------- |
| `chat_id` | string | +            | Идентификатор чата получателя |

#### Пример запроса
```json
{
  "client": {
    "chat_id": "xxxxxxxxx"
  },
  "level": ["verbose"],
  "priority": ["lowest"]
}
```

#### Пример ответа
```json
{
  "id": 1000,
  "chat_sn": "telegram_custom",
  "chat_icon_url": "/img/icons/chats/telegram_custom.svg",
  "chat_auth_id": 100,
  "title": "Mr. Smith",
  "is_group": 0,
  "enabled": 1,
  "priority": [
    "lowest"
  ],
  "level": [
    "verbose"
  ],
  "created_at": 1622505600,
  "updated_at": 1622506200
}
```

## Удаление
> POST [/channel/chat/<channel_chat_id>/delete](https://notify.events/api/v1/channel/chat/<channel_chat_id>/delete)

Позволяет удалить указанного получателя с канала.

### Параметры в URL

| Имя                | Тип      | Обязательный | Описание                           |
| ------------------ | -------- | ------------ | ---------------------------------- |
| `channel_chat_id`  | integer  | +            | Идентификатор получателя на канале |


# Инструкция по созданию первой интеграции

Для того чтобы подключить вашу систему к API, в первую очередь вам необходимо создать учётную запись на сервисе [Notify.Events](https://notify.events) и получить свой API-токен.

> Далее вы сможете настроить канал, подписать не него пользователя и начать оправлять ему уведомления.

Рассмотрим последовательность дальнейших действий, на примере отправки уведомлений вашему пользователю с использованием собственного Telegram-бота, посредством вызова Webhook:

1. Создать и настроить вашего Telegram-бота, получить его токен
2. [Добавить Telegram Custom интеграцию](http://local.notify.events/ru/panel/user/chat-auth) в свой аккаунт Notify.Events, указав в форме токен созданного бота.
3. Получить числовой идентификатор интеграции, созданной на шаге 2 (можете увидеть в URL)
4. Используя API, создать канал и заполнить поле chat_auths следующим образом:
```json
{
  "title": "Hello world channel",
  "public_subscribe": 0,
  "chat_auths": [
    {
      "chat_sn": "telegram_custom",
      "chat_auth_id": <идентификатор интеграции>
    }
  ]
}
```
5. Получив в ответ идентификатор канала, добавить на него источник:
```json
{
  "title": "Webhook",
  "source_sn": "incoming-webhook"
}
```

В ответ, в поле `webhook_url`, вы получите адрес, на который будете совершать запросы для отправки уведомлений подписчикам канала. Подробнее о формате запросов, вы можете прочитать в инструкции к источнику, перейдя в созданный в вашем канале источник через интерфейс панели Notify.Events.  

6. Далее вам необходимо получить идентификатор чата вашего пользователя в Telegram.
7. Используя полученный идентификатор пользователя, создать нового получателя на канале:
```json
{
  "chat_auth_id": <идентификатор интеграции>,
  "chat_sn": "telegram_custom",
  "client": {
    "chat_id": <идентификатор пользователя в Telegram>
  }
}
```
8. Отправить запрос на `webhook_url` (полученный на шаге 5) и удостовериться, что пользователь получил сообщение в чат с вашим Telegram-ботом.  
