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
            "firstName": "uuu",
            "lastName": "zzzz",
            "biography": "aaaaaaaaaaaaaaa",
            "padron": "992255",
            "career": "ingeniero",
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
                    "company": "rzzzzzzzzzzzzzz",
                    "position": "zzzzzzzzzzzzzzzzzzzzzzzzzzzzzz",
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
                },
                {
                    "id": 5,
                    "company": "red Bee",
                    "position": "developer",
                    "dateInterval": {
                        "init": "2015-02-01T00:00:00.000Z",
                        "end": "2017-02-01T00:00:00.000Z"
                    }
                }
            ],
            "educations": [
                {
                    "id": 3,
                    "diploma": "888888888888888888888",
                    "institute": {
                        "id": 3,
                        "name": "elHuergo"
                    },
                    "dateInterval": {
                        "init": "2015-02-01T00:00:00.000Z",
                        "end": "2017-02-01T00:00:00.000Z"
                    }
                },
                {
                    "id": 4,
                    "diploma": "888888888888888888888",
                    "institute": {
                        "id": 4,
                        "name": "elHuergo"
                    },
                    "dateInterval": {
                        "init": "2015-02-01T00:00:00.000Z",
                        "end": "2017-02-01T00:00:00.000Z"
                    }
                },
                {
                    "id": 5,
                    "diploma": "888888888888888888888",
                    "institute": {
                        "id": 5,
                        "name": "elHuergo"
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
**JSON respuesta exitosa**
```json
{
    "result": "ok",
    "message": "Profile has been updated"
}
```