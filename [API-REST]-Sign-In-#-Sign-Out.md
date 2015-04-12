POST | /api/users/sign_in
-----|-------------------

**HTTP HEADERS**

Header       | Value
:------------|:----------------
Content-Type | application/json

**JSON de parámetros**
```json
{
  "email"   : "username@mail.com (obligatorio)",
  "password": "12345678          (obligatorio)"
}
```
**Respuestas**

HTTP Status Code | Razón                                 | Atributos del JSON de respuesta
:----------------|:--------------------------------------|:-------------------------------------------
200 OK           | Usuario conectado existosamente       | result: ok, message: Sign in succes, userToken
400 Bad Request  | Faltan parámetros requeridos          | result: error, message: Missing required parameters
401 Unauthorized | Los parámetros de login son inválidos | result: error, message: Invalid email or password

***

DELETE | /api/users/sign_out
-------|--------------------

**URL Params**
* userToken

*Ejemplo:* /api/users/sign_out?userToken=NzSiqrJFxnXBRcJR1X2h

**Respuestas**

HTTP Status Code | Razón                              | Atributos del JSON de respuesta
-----------------|:-----------------------------------|:-------------------------------------------
200 OK           | Usuario desconectado existosamente | result: ok, message: Sign out succes
400 Bad Request  | Faltan parámetros requeridos       | result: error, message: Missing required parameters
404 Not found    | No existe sesión con el token dado | result: error, message: Invalid email or password