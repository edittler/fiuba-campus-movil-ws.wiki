 GET | /api/users/:id
-----|---------------

**Ejemplo de uso:** /api/users/1?userToken=xhoNQZdXpGdSoUCcNk_m

**JSON de respuesta existosa**

```json
{
    "result": "ok",
    "message": "Get user profile sucess",
    "data": {
        "profile": {
            "firstName": "tom",
            "lastName": "rea",
            "biography": "aaaaaaaaaaaaaaa",
            "padron": "992255",
            "location": {
                "latitude": "",
                "longitude": ""
            },
            "nationality": "argenchino",
            "city": "bs as",
            "phone": "231231123321",
            "jobs": [
                {
                    "id": 1,
                    "company": "rxxxxxxxxxxxxxxxxxe",
                    "position": "developer",
                    "dateInterval": {
                        "init": "2015-02-01T00:00:00.000Z",
                        "end": "2017-02-01T00:00:00.000Z"
                    }
                },
                {
                    "id": 2,
                    "company": "zzzzzzzzzzzzzzzzzzzzzzzzzzzzz",
                    "position": "developer",
                    "dateInterval": {
                        "init": "2015-02-01T00:00:00.000Z",
                        "end": "2017-02-01T00:00:00.000Z"
                    }
                },
                {
                    "id": 3,
                    "company": "red Bee",
                    "position": "developer",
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

POST | /api/users/:id/edit
-----|--------------------

*Ejemplo de uso:* /api/users/1/edit

**JSON para comunicarse con el web service**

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