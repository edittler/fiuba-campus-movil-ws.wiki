 GET | /api/users/:id
-----|---------------

Servicio para obtener los datos de perfil del usuario cuyo ID se encuentra en la URL.

**Ejemplo de uso:** /api/users/1?userToken=xhoNQZdXpGdSoUCcNk_m

**JSON de respuesta existosa**

```json
{
    "result": "ok",
    "message": "Get user profile sucess",
    "data": {
        "profile": {
            "firstName": "Tom",
            "lastName": "Reale",
            "picture": "/system/profiles/pictures/000/000/001/thumb/image.png",
            "biography": "Mi biografía",
            "nationality": "argentino",
            "city": "Buenos Aires",
            "phone": "011 15 3857 3928",
            "friendship": "yourself",
            "location": {
                "latitude": "",
                "longitude": ""
            },
            "academicInfo": {
                "padron": "92255",
                "career": "Ing. Informática"
            },
            "jobs": [
                {
                    "id": 3,
                    "company": "Red Bee",
                    "position": "Developer",
                    "dateInterval": {
                        "init": "2015-02-01T00:00:00.000Z",
                        "end": "2017-02-01T00:00:00.000Z"
                    }
                }
            ],
            "educations": [
                {
                    "id": 3,
                    "diploma": "Técnico",
                    "institute": {
                        "id": 3,
                        "name": "El Huergo"
                    },
                    "dateInterval": {
                        "init": "2015-02-01T00:00:00.000Z",
                        "end": "2017-02-01T00:00:00.000Z"
                    }
                }
            ]
        }
    }
}
```

***

POST | /api/users/:id/edit
-----|--------------------

Servicio para actualizar los datos básicos del perfil del usuario. Para agregar o editar trabajos o títulos educativos visite la documentación de [Jobs](https://github.com/ezeperez26/fiuba-campus-movil-ws/wiki/%5B-API-REST-%5D-Jobs).

Header       | Value
:------------|:----------------
Content-Type | application/json

**JSON de parámetros** (verificar si está actualizado)

```json
{
    "userToken": "xhoNQZdXpGdSoUCcNk_m",
    "data": {
        "profile": {
            "firstName": "uuu",
            "lastName": "zzzz",
            "biography": "aaaaaaaaaaaaaaa",
            "padron": "992255",
            "nationality": "argenchino",
            "city": "bs as",
            "phone": "231231123321"
        }
    }
}
```

**JSON respuesta exitosa**
```json
{
    "result": "ok",
    "message": "Profile has been updated"
}
```

***

 POST | /api/users/upload_profile_picture
------|----------------------------------
Sube una imagen (codificada en [Base64](http://en.wikipedia.org/wiki/Base64)) al servidor para configurarla como imagen de perfil del usuario conectado.

Header       | Value
:------------|:----------------
Content-Type | application/json

**JSON de parámetros**
```json
{
  "userToken": "f6UQ6XMdhGx7CeVXP4fq",
  "image": {
      "filename": "original_filename.jpg",
      "content": "<Base64Encoded data>",
      "contentType": "<image content type> # e.g. image/jpeg, image/png"
    }
}
```

**Respuestas**

HTTP Status Code | Razón                                        | Atributos del JSON de respuesta
:----------------|:---------------------------------------------|:-------------------------------------------
200 OK           | La imagen de perfil fue subida existosamente | result: ok, message: Upload profile image success 
400 Bad Request  | Faltan parámetros requeridos                 | result: error, message: Missing required parameters
500 Internal Server Error | Hubo un error al subir la imagen    | result: error, message: An error has occurred. Try again with another image.
