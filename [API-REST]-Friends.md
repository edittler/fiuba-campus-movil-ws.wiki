GET | /api/friends
----|-------------------

Obtener los amigos del usuario conectado.

**URL Params**
* userToken

*Ejemplo:* /api/friends?userToken=NzSiqrJFxnXBRcJR1X2h

**Respuestas**

HTTP Status Code | Razón                                  | Atributos del JSON de respuesta
:----------------|:---------------------------------------|:-------------------------------------------
200 OK           | Se obtuvieron los amigos existosamente | result: ok, message: Sign in succes, data: (Ver abajo)

**JSON de respuesta existosa**

```json
{
    "result": "ok",
    "message": "Get friends success",
    "data": {
        "friends": [
            {
                "userId": 1,
                "email": "usermail1@gmail.com",
                "firstName": "userFirstName1",
                "lastName": "userLastName1",
            },
            {
                "userId": 2,
                "email": "usermail2@gmail.com",
                "firstName": "userFirstName2",
                "lastName": "userLastName2",
            }
        ]
    }
}
```

GET | /api/friends/pending_friendship_requests
----|-----------------------------------------

Obtener las solicitudes de amistad pendientes del usuario conectado.

**URL Params**
* userToken

*Ejemplo:* /api/friends/pending_friendship_requests?userToken=NzSiqrJFxnXBRcJR1X2h

**Respuestas**

HTTP Status Code | Razón                                  | Atributos del JSON de respuesta
:----------------|:---------------------------------------|:-------------------------------------------
200 OK           | Se obtuvieron los amigos existosamente | result: ok, message: Sign in succes, data: (Ver abajo)

**JSON de respuesta existosa**

```json
{
    "result": "ok",
    "message": "Get pending friendship requests success",
    "data": {
        "pendingFriendshipRequests": [
            {
                "userId": 1,
                "email": "usermail1@gmail.com",
                "firstName": "userFirstName1",
                "lastName": "userLastName1",
            },
            {
                "userId": 2,
                "email": "usermail2@gmail.com",
                "firstName": "userFirstName2",
                "lastName": "userLastName2",
            }
        ]
    }
}
```

***

POST | /api/friends/send_friendship_request
-----|-------------------------------------

Enviar una solicitud de amistad a otro usuario.

Header       | Value
:------------|:----------------
Content-Type | application/json

**JSON de parámetros**
```json
{
  "userToken"     : "NzSiqrJFxnXBRcJR1X2h (obligatorio)",
  "invitedUserId" : "2                    (obligatorio)"
}
```

**Respuestas**

HTTP Status Code | Razón                                       | Atributos del JSON de respuesta
:----------------|:--------------------------------------------|:-------------------------------------------
200 OK           | Invitación de amistad enviada existosamente | result: ok, message: Sign out succes
400 Bad Request  | Faltan parámetros requeridos                | result: error, message: Missing required parameters
409 Conflict     | Ya se ha enviado un solicitud al usuario    | result: error, message: Frienship request has been sent