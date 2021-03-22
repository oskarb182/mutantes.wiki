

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