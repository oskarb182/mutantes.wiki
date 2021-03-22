# Diagrama de la solución

![](https://user-images.githubusercontent.com/17339121/111927319-51ee0d80-8a7e-11eb-9e93-49656a6e0662.png)
<br/>
# Componentes Utilizados AWS <br/>
- API Gateway: Servicio de integración para exponer APIS.<br/>
- AWS lambda: Servicio de computo para ejecución de funciones<br/>
- AWS IAM: Servicio utilizado para el manejo de roles sobre las funciones Lambda<br/>
- AWS SQS: Servicio administrado de colas para el manejo de mensajes.<br/>
- AWS CloudWatch: Servicio utilizado para obtener los logs de las ejecuciones de las funciones. <br/>
- AWS DynamoDB<br/>

# Funciones Lambda <br/>

- get-stadistics-function: Función que permite obtener las estadisticas de cantidad de Humanos y Mutantes.<br/>
- post-adn-function: Función que permite persistir los ADN que han sido validados <br/>
- validate-mutant-function: Funciòn que permite analizar ADN recibido y enviar solicitud de guardado de ADN. <br/>

# Entorno de desarrollo <br/>
- Eclipse 2019 + Plugin AWS<br/>
- Java 1.8<br/>

# Justificación <br/>
Dato el requerimiento de cantidad de solicitudes por segundo (Entre 100 y 1millón de peticiones por segundo), la solución se baso en una arquitectura serverless sobre el provedor de nube AWS dadas las ventajas de una arquitectura serverless en cuanto al escalamiento automatico y los bajos costos. <br/>

## API de analisis de ADN<br/>
**URL**: https://{API}.execute-api.us-east-1.amazonaws.com/dev/mutant <br/>
**Method**: POST<br/>
Request Sample: <br/>
{	
	"dna":[ "WTGCGA","CAGTGC","TTATGT","AGAAGG","CCCCTA","TCACTG"]
}
<br/>
Response Sample: <br/>
{
    "result": {
        "status": 200,
        "message": "OK"
    }
}
<br/>
## API de Consulta de estadisticas<br/>
**URL**: https://{API}.execute-api.us-east-1.amazonaws.com/dev/stats<br/>
**Method**: GET<br/>
**Request**: N/A<br/>
**Response**:<br/>
{
    "result": {
        "status": 200,
        "message": "OK"
    },
    "count_mutant_dna": 2,
    "count_human_dna": 2,
    "ratio": 1.0
} 