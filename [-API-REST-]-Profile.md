/api/users/      

# Single user operations 
get    ':id'      => 'profile#show'
------------|-------------------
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