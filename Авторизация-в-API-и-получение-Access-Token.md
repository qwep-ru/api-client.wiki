POST /authorization

Параметры:
- authorizationCode — код авторизации, text

Ответ:
- token — токен для осуществления запросов к API, text (**Внимание!** полученный токен нужно использовать для всех последующих запросов к API. Получать новый, только, в случае компрометации текущего токена. За каждый запрос на получение токена уменьшается счетчик поиска)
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

