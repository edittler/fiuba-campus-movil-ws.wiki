GET | /api/groups
----|-------------------

Obtener los grupos a los que el usuario está suscripto.

**URL Params**
* userToken

*Ejemplo:* /api/groups?userToken=NzSiqrJFxnXBRcJR1X2h

**Respuestas**

HTTP Status Code | Razón                                  | Atributos del JSON de respuesta
:----------------|:---------------------------------------|:-------------------------------------------
200 OK           | Se obtuvieron los grupos existosamente | result: ok, message: Get groups success, data: (Ver abajo)

**JSON de respuesta existosa**

```json
{
    "result": "ok",
    "message": "Get groups success",
    "data": {
        "groups": [
            {
                "groupId": 6,
                "name": "Mi grupo 1",
                "description": ""
            },
            {
                "groupId": 2,
                "name": "Mi grupo 2",
                "description": "Mi hermoso primer grupo"
            }
        ]
    }
}
```

***

POST | /api/groups
-----|-------------------------------------

Crear un grupo

Header       | Value
:------------|:----------------
Content-Type | application/json

**JSON de parámetros**
```json
{
  "userToken": "-N9QG9jNuhF3wjiNtuoG",
  "group": {
      "name": "Mi grupo 1                                   (obligatorio)",
      "description": "Mi primer grupo en FIUBA Campus Móvil (opcional)"
  }
}
```

**Respuestas**

HTTP Status Code | Razón                        | Atributos del JSON de respuesta
:----------------|:-----------------------------|:-------------------------------------------
201 Created      | Grupo creado existosamente   | result: ok, message: Create group success
400 Bad Request  | Faltan parámetros requeridos | result: error, message: Missing required parameters