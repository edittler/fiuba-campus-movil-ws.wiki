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