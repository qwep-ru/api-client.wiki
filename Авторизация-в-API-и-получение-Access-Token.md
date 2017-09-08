При регистрации в сервисе вам выдается код авторизации, а также создается приложение. У вашего первого приложения по умолчанию задается идентификатор 1.

POST /authorization

Параметры:
- authorizationCode — код авторизации
- applicationId — ID приложения

Пример:

Запрос:
```
POST http://userapi.qwep.ru/authorization?json HTTP/1.1

{
        "Request": {
		"RequestData": {
			"authorizationCode": "QWERTY",
			"applicationId": "1"
		}
	}
}
```

Ответ:
```
{"Response":{"entity":{"token":"SECRET","type":"Bearer"},"errors":[],"warnings":[]}}
```

