При регистрации в сервисе вам выдается код авторизации, а также создается приложение. У вашего первого приложения по умолчанию задается идентификатор "1".

**Если у вас куплена подписка QWEP**, то в качестве authorizationCode можно указать код подписки. При этом, согласно сроку вашей подписки, вам присвоится тарифный план "Демо" - 300 поисков в  месяц, в течение срока подписки.

POST /authorization

Параметры:
- authorizationCode — код авторизации, text
- applicationNum — ID приложения, integer

Ответ:
- token — токен для осуществления запросов к API, text
- type — тип токена (Bearer), text

**Пример:**

Запрос:
```
POST https://userapi.qwep.ru/authorization?json HTTP/1.1

{
        "Request": {
		"RequestData": {
			"authorizationCode": "SAIUUCJIAMEJHFIUA33SA",
			"applicationNum": "1"
		}
	}
}
```

Ответ:
```JSON
{
	"Response": {
		"entity": {
			"token": "n439fn3nn2jsoasmnsh437dnbc94b48cb",
			"type": "Bearer"
		},
		"errors": [],
		"warnings": []
	}
}
```

