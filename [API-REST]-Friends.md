GET | /api/friends
----|-------------------

**URL Params**
* userToken

*Ejemplo:* /api/friends?userToken=NzSiqrJFxnXBRcJR1X2h

**Respuestas**

HTTP Status Code | Razón                                  | Atributos del JSON de respuesta
:----------------|:---------------------------------------|:-------------------------------------------
200 OK           | Se obtuvieron los amigos existosamente | result: ok, message: Sign in succes, data: (Ver abajo)

**JSON de respuesta existosa**

```json

```

***

POST | /api/friends/send_friendship_request
-----|-------------------------------------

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