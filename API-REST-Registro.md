**URL:** URL_SITIO/api/users/sign_up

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
**HTTP Status Code:** 201 Created

**JSON**
```json
{
  "sucess" : true
}
```