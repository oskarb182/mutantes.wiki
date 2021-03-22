

## API de analisis de ADN
**URL**: https://{API}.execute-api.us-east-1.amazonaws.com/dev/mutant
**Method**: POST
Request Sample: 
{	
	"dna":[ "WTGCGA","CAGTGC","TTATGT","AGAAGG","CCCCTA","TCACTG"]
}

## API de Consulta de estadisticas
**URL**: https://{API}.execute-api.us-east-1.amazonaws.com/dev/stats
**Method**: GET
**Request**: NA
**Response**:
{
    "result": {
        "status": 200,
        "message": "OK"
    },
    "count_mutant_dna": 2,
    "count_human_dna": 2,
    "ratio": 1.0
} 