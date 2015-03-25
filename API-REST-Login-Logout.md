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