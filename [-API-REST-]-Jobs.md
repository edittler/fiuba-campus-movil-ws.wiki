/api/jobs/ | post 'create_job' => 'job#create'
------------|-------------------
Ejemplo de uso : localhost:3000/api/jobs/create_job?userToken=xhoNQZdXpGdSoUCcNk_m

**position y dateInterval INIT son necesarios para crear un job!**

**JSON para comunicarse con el webservice**

```json
{
	"job":{
           "company": "red Bee",
           "position": "developer",
           "dateInterval": {
                "init": "01/02/2015",
                "end": "01/02/2017"
        	}
   	}
}
```
**JSON respuesta exitosa **
```json
{"result":"ok","message":"Job has been created"}
```

/api/users/ | post    ':id/edit'  => 'job#edit'
------------|-------------------
Ejemplo de uso : localhost:3000/api/jobs/1/edit?userToken=xhoNQZdXpGdSoUCcNk_m

**JSON para comunicarse con el web service**

```json
{
	"job":{
           "company": "rxxxxxxxxxxxxxxxxxe",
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