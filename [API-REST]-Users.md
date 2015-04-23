GET | /api/users/search
----|-------------------

Búsqueda básica de usuarios. Para cada usuario encontrado se indica si es amigo, tiene solicitud pendiente, solicitud enviada o no es amigo.

**URL Params**
* userToken
* query

*Ejemplo:* /api/users/search?userToken=NzSiqrJFxnXBRcJR1X2h&query=name

**Respuestas**

HTTP Status Code | Razón                                 | Atributos del JSON de respuesta
:----------------|:--------------------------------------|:-------------------------------------------
200 OK           | Se encontraron usuarios existosamente | result: ok, message: Basic search results, data: (Ver abajo)

**JSON de respuesta existosa**

query: fran

```json
{
    "result": "ok",
    "message": "Basic search results",
    "data": {
        "usersByName": [
            {
                "userId": 6,
                "email": "fgomez@domain.com",
                "firstName": "franco",
                "lastName": "gomez",
                "friendship": "pendingFriendshipRequest",
                "friendshipRequestId": 3
            }
        ],
        "usersByCity": [
            {
                "userId": 3,
                "email": "treale@domain.com",
                "firstName": "Tom",
                "lastName": "Reale",
                "match": "Valle de francia",
                "friendship": "friendshipRequestSent"
            }
        ],
        "usersByNationality": [
            {
                "userId": 1,
                "email": "dmontoya@domain.com",
                "firstName": "Diego",
                "lastName": "Montoya",
                "match": "frances",
                "friendship": "noFriends"
            }
        ]
    }
}
```
