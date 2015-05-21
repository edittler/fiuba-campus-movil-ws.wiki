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

***

GET | /api/groups/search
----|-------------------------------------

Búsqueda básica de grupos. Para cada grupo se indica si es miembro o no.

**URL Params**
* userToken
* query

*Ejemplo:* /api/groups/search?userToken=NzSiqrJFxnXBRcJR1X2h&query=name

**Respuestas**

HTTP Status Code | Razón                                 | Atributos del JSON de respuesta
:----------------|:--------------------------------------|:-------------------------------------------
200 OK           | Se encontraron usuarios existosamente | result: ok, message: Basic search results, data: (Ver abajo)

**JSON de respuesta existosa**

query: grupo

```json
{
    "result": "ok",
    "message": "Group basic search results",
    "data": {
        "groupsByName": [
            {
                "groupId": 1,
                "name": "Grupo de escabio",
                "description": "Grupo para organizar juntadas de escabio los 365 días del año",
                "isMember": true
            },
            {
                "groupId": 2,
                "name": "Grupo de autoayuda",
                "description": "Pare de sufrir!!!",
                "isMember": false
            }
        ]
    }
}
```

***

POST | /api/groups/:id/join
-----|-------------------------------------

El usuario conectado se une al grupo

Header       | Value
:------------|:----------------
Content-Type | application/json

**JSON de parámetros**
```json
{
  "userToken": "-N9QG9jNuhF3wjiNtuoG"
}
```

**Respuestas**

HTTP Status Code | Razón                        | Atributos del JSON de respuesta
:----------------|:-----------------------------|:-------------------------------------------
200 OK           | El usuario se unió correctamente | result: ok, message: It has joined the group correctly
404 Not Found    | El grupo no existe           | result: error, message: The group does not exist
409 Conflict     | El usuario ya es miembro     | result: error, message: Already a member of the group

***

GET | /api/groups/:id/members
----|-------------------

Obtener los miembros de un grupo a los que el usuario está suscripto.

**URL Params**
* userToken

*Ejemplo:* /api/groups/1/members?userToken=NzSiqrJFxnXBRcJR1X2h

**Respuestas**

HTTP Status Code | Razón                                  | Atributos del JSON de respuesta
:----------------|:---------------------------------------|:-------------------------------------------
200 OK           | Se obtuvieron los grupos existosamente | result: ok, message: Get groups success, data: (Ver abajo)
404 Not Found    | No existe el grupo                     | result: error, message: The group does not exist

**JSON de respuesta existosa**

```json
{
    "result": "ok",
    "message": "Get group members success",
    "data": {
        "group": {
            "id": 1,
            "name": "Grupo de escabio",
            "description": "Grupo para organizar juntadas de escabio los 365 días del año",
            "members": [
                {
                    "userId": 1,
                    "firstName": "Tom",
                    "lastName": "Reale"
                },
                {
                    "userId": 8,
                    "firstName": "Diego",
                    "lastName": "Ramiro"
                }
            ]
        }
    }
}
```