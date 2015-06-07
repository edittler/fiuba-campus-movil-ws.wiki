POST | /api/groups/:id/uploaded_data
-----|---------------------

** ABSOLUTAMENTE TODOS los datos son necesarios. GroupID van por URL y user por authentication_token**
**JSON para comunicarse con el webservice**

```json
{
    "userToken": "f6UQ6XMdhGx7CeVXP4fq",
    "uploadedDatum": {
        "name": "archivoSimpatico",
        "url": <someUrlRoute>,
        "type": "text"
    }
}
```

**JSON respuesta exitosa**
```json
{
    "result": "ok",
    "message": "Uploaded datum success"
}
```

GET | /api/groups/:id/uploaded_data
-----|---------------------
```json
{
    "result": "ok",
    "message": "Get uploaded data",
    "data": {
        "groupUploadedData": [
            {
                "id": 1,
                "name": "archivoSimpatico",
                "url": "http://pastebin.com/qQtFBVf6",
                "fileType": "text",
                "authorId": 1,
                "authorFirstName": "uuu",
                "authorLastName": "zzzz",
                "creationDate": "2015-06-01T13:25:46.784Z"
            },
            {
                "id": 2,
                "name": "archivoSimpatico2",
                "url": "http://pastebin.com/35nvimyP",
                "fileType": "text",
                "authorId": 1,
                "authorFirstName": "uuu",
                "authorLastName": "zzzz",
                "creationDate": "2015-06-01T13:27:15.048Z"
            }
        ]
    }
}
```