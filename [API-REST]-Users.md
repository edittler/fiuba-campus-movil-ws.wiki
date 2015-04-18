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

```json
{
    "result": "ok",
    "message": "Basic search results",
    "data": {
        "users": [
            {
                "userId": 2,
                "email": "username1@mail.com",
                "firstName": "First Name 1",
                "lastName": "Last Name 1",
                "friendship": "friends"
            },
            {
                "userId": 3,
                "email": "username2@mail.com",
                "firstName": "First Name 2",
                "lastName": "Last Name 2",
                "friendship": "friendshipRequestSent"
            },
            {
                "userId": 4,
                "email": "username3@mail.com",
                "firstName": "First Name 3",
                "lastName": "Last Name 3",
                "friendship": "pendingFriendshipRequest",
                "friendshipRequestId": 4
            },
            {
                "userId": 5,
                "email": "username4@mail.com",
                "firstName": "First Name 4",
                "lastName": "Last Name 4",
                "friendship": "noFriends"
            }
        ]
    }
}
```
