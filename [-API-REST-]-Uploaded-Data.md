POST | /api/groups/:id/uploaded_datum
-----|---------------------

** ABSOLUTAMENTE TODOS los datos son necesarios **

**JSON para comunicarse con el webservice**

```json
{
    "userToken": "f6UQ6XMdhGx7CeVXP4fq",
    "uploadedDatum": {
        "name": "archivoSimpatico",
        "url": <someUrlRoute>,
        "type": "text",
        "uploader_name": "tom@fiuba.kb",
    }
}
```

**JSON respuesta exitosa**
```json
{
    "result": "ok",
    "message": "Uploaded datum success"
}