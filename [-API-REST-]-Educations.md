POST | /api/educations/create_education
-----|---------------------

**institute NAME y dateInterval INIT son necesarios para crear una education!**

**JSON para comunicarse con el webservice**

```json
{
	"education":{
      "diploma" : "888888888888888888888",
      "institute" : {
        "name": "elHuergo"
      },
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
    "message": "Education has been created"
}
```

POST | /api/educations/:id/edit
-----|-------------------

**JSON para comunicarse con el web service**

```json
{
	"education":{
      "diploma" : "q",
           "institute": {
                "name": "ujjj"
        	},
           "dateInterval": {
                "init": "11/07/2015",
                "end": "01/02/2017"
        	}
   	}
}
```

**JSON respuesta exitosa**

```json
{
    "result": "ok",
    "message": "Education has been updated"
}
```

POST | /api/educations/:id/destroy
-----|-------------------
```json
{
    "result": "ok",
    "message": "Education has been deleted"
}
```