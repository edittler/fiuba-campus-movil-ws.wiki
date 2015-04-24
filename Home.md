# Wiki de FIUBA Campus Móvil (Web Service)

## API REST
A continuación se detallarán los métodos más comunes de la API Restful y las respuestas más comunes.

### Métodos
* [Sign Up](https://github.com/ezeperez26/fiuba-campus-movil-ws/wiki/[API-REST]-Sign-Up)
* [Sign In # Sign Out](https://github.com/ezeperez26/fiuba-campus-movil-ws/wiki/[API-REST]-Sign-In-%23-Sign-Out)
* [Users](https://github.com/ezeperez26/fiuba-campus-movil-ws/wiki/[API-REST]-Users)
* [Profile](https://github.com/ezeperez26/fiuba-campus-movil-ws/wiki/[-API-REST-]-Profile)
* [Jobs](https://github.com/ezeperez26/fiuba-campus-movil-ws/wiki/[-API-REST-]-Jobs)
* [Friends](https://github.com/ezeperez26/fiuba-campus-movil-ws/wiki/[API-REST]-Friends)
* [Groups](https://github.com/ezeperez26/fiuba-campus-movil-ws/wiki/[API-REST]-Groups)

### Respuestas más comunes
HTTP Status Code | Razón                              | Atributos del JSON de respuesta
:----------------|:-----------------------------------|:-------------------------------------------
400 Bad Request  | Falta el parámetro _userToken_     | result: error, message: Missing userToken parameter
404 Not found    | No existe sesión con el token dado | result: error, message: Invalid userToken