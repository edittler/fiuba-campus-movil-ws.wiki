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
                "picture": "/profiles/pictures/000/001/thumb/image.jpg"
            },
            {
                "userId": 2,
                "email": "usermail2@gmail.com",
                "firstName": "userFirstName2",
                "lastName": "userLastName2",
                "picture": "/profiles/pictures/000/002/thumb/image.jpg"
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
                "friendshipRequestId": 2,
                "userId": 1,
                "email": "usermail1@gmail.com",
                "firstName": "userFirstName1",
                "lastName": "userLastName1",
                "picture": "/profiles/pictures/000/003/thumb/image.jpg"
            },
            {
                "friendshipRequestId": 3,
                "userId": 2,
                "email": "usermail2@gmail.com",
                "firstName": "userFirstName2",
                "lastName": "userLastName2",
                "picture": "/profiles/pictures/000/004/thumb/image.jpg"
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
200 OK           | Invitación de amistad enviada existosamente | result: ok, message: Frienship request sent
400 Bad Request  | Faltan parámetros requeridos                | result: error, message: Missing required parameters
409 Conflict     | Ya se ha enviado un solicitud al usuario    | result: error, message: Frienship request has been sent

***

POST | /api/friends/respond_friendship_request
-----|-------------------------------------

Responde una solicitud de amistad de otro usuario.

Header       | Value
:------------|:----------------
Content-Type | application/json

**JSON de parámetros**
```json
{
  "userToken"                : "NzSiqrJFxnXBRcJR1X2h (obligatorio)",
  "friendshipRequestId"      : "2                    (obligatorio)",
  "friendshipRequestResponse": "accept/reject        (obligatorio)"
}
```

**Respuestas**

HTTP Status Code | Razón                                       | Atributos del JSON de respuesta
:----------------|:--------------------------------------------|:-------------------------------------------
200 OK           | Invitación de amistad enviada existosamente | result: ok, message: Friendship request has been accepted/rejected
404 Not Found    | Solicitud de amistad no encontrada          | result: error, message: Friendship request no exists
401 Unauthorized | Se desea responder una solicitud que no pertenece al usuario | result: error, message: Friendship request does not belong to the user
400 Bad Request  | Respuesta incorrecta de la solicitud        | result: error, message: Friendship request response is invalid. Please, use 'accept' or 'reject' response.