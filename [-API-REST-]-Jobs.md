POST | /api/jobs/create_job
-----|---------------------

**position y dateInterval INIT son necesarios para crear un job!**

**JSON para comunicarse con el webservice**

```json
{
    "userToken": "f6UQ6XMdhGx7CeVXP4fq",
    "job": {
        "company": "red Bee",
        "position": "developer",
        "dateInterval": {
            "init": "01/02/2015",
            "end": "01/02/2017"
        }
    }
}
```

**JSON respuesta exitosa**
```json
{
    "result": "ok",
    "message": "Job has been created"
}
```

POST | /api/jobs/:id/edit
-----|-------------------

**JSON para comunicarse con el web service**

```json
{
    "userToken": "f6UQ6XMdhGx7CeVXP4fq",
    "job": {
        "company": "red Bee",
        "position": "developer",
        "dateInterval": {
            "init": "01/02/2015",
            "end": "01/02/2017"
        }
    }
}
```

**JSON respuesta exitosa**

```json
{
    "result": "ok",
    "message": "Job has been updated"
}
```

POST | /api/jobs/:id/destroy
-----|-------------------
```json
{
    "result": "ok",
    "message": "Job has been deleted"
}
```