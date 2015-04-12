**POST** | /api/users/sign_up
---------|-------------------

**HTTP HEADERS**

Header       | Value
:------------|:----------------
Content-Type | application/json

**JSON de parámetros**
```json
{
  "email":    "username@mail.com (obligatorio)",
  "password": "12345678          (obligatorio)"
}
```
**Respuestas**

HTTP Status Code | Razón                                | Atributos del JSON de respuesta
:----------------|:-------------------------------------|:-------------------------------------------
201 Created      | Usuario creado existosamente         | result: ok, message: User has been created
400 Bad Request  | Faltan parámetros requeridos         | result: error, message: Missing required parameters
409 Conflict     | Ya existe un usuario con los parámetros dados | result: error, message: User already exist
