## Login
**URL:** URL_SITIO/api/users/sign_in

**HTTP METHOD:** POST

**HTTP HEADERS**
* Content-Type: application/json

**JSON**
```json
{
  "email": "username@mail.com",
  "password": "12345678"
}
```
### Respuestas
#### Login existoso
**HTTP Status Code:** 200 OK

**JSON**
```json
{
  "email": "username@mail.com",
  "user_token":"VjpexC2bgK89sDsmdVop"
}
```

## Logout
**URL:** URL_SITIO/api/users/sign_out

**HTTP METHOD:** DELETE

**URL Parameters**
* user_token

*Ejemplo:* URL_SITIO/api/users/sign_out?user_token=NzSiqrJFxnXBRcJR1X2h

### Respuestas
#### Logout existoso
**HTTP Status Code:** 200 OK