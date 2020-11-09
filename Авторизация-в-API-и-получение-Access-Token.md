POST /authorization

Параметры:
- authorizationCode — код авторизации, text

Ответ:
- token — токен для запросов к API, text (Полученный токен нужно использовать для всех последующих запросов к API. За каждый запрос на получение токена **уменьшается счетчик поиска**)
- type — тип токена (Bearer), text

**Пример:**

Запрос:
```
POST https://userapi.qwep.ru/authorization?json HTTP/1.1

{
        "Request": {
		"RequestData": {
			"authorizationCode": "SAIUUCJIAMEJHFIUA33SA"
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

