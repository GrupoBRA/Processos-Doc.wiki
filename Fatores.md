
# Fatores de atualização monetária

### POST /v1/fatores/

- Verificar se o usuário possui permissão para acessar este recurso ou retornar status-code 401
- Validar o input ou retornar status-code 406
- Verificar que o valor informado em "portaria" ainda não existe na entidade ou retornar status-code 409
- Inserir os dados na collection [fatores](https://github.com/GrupoBRA/Processos-Doc/wiki/FatoresModel)

Header: 
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Body:
```Javascript
{
    "portaria": "Portaria SEPRT/ME 1406/2019", // texto simples
    "publicacao": "2019-12-16", // data
    "fatores": [
        {
          "mes": 7,  // int(2):  1-12
          "ano": 1994,  // int(4): 1 - 9999
          "fator": 7.94933  // float()
        }
    ]
}
```
Resposta:

> 201 | 401 | 403 | 404 | 405 | 406 


### GET /v1/fatores/

- Verificar se o usuário possui permissão para acessar este recurso ou retornar status-code 401
- Listar todos os dados presentes na collection [fatores](https://github.com/GrupoBRA/Processos-Doc/wiki/FatoresModel), de acordo com o modelo abaixo:

Header: 
> Authorizarion: Bearer {JWT}

Resposta:
```Javascript
{
    "success": true,
    "data": {
        "ProcessosAPI":[
            {
	        "id": "{snowflake_id}",
                "portaria": "Portaria SEPRT/ME 1406/2019", // texto simples
                "publicacao": "2019-12-16", // data
                "fatores": [
                    {
                      "mes": 7,  // int(2):  1-12
                      "ano": 1994,  // int(4): 1 - 9999
                      "fator": 7.94933  // float(10,2)
                    }
                ],
                "active": true,
                "uupfid": "{snow-flake-id}",
                "data_hora": "YYYY-MM-DD HH:MM:SS",
            }
        ]
    }
}
```
Resposta:

> 200 | 401 | 403 | 404 

### PUT /v1/fatores/{id}/

- Verificar se o usuário possui permissão para acessar este recurso ou retornar status-code 401
- Verificar se a {id} informada existe na collection ou retornar status-code 404
- Validar o input ou retornar status-code 406
- Atualizar os dados na collection [fatores](https://github.com/GrupoBRA/Processos-Doc/wiki/FatoresModel)
  * sobrescrever todos os dados existentes pelos novos dados enviados

Header: 
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Body:
```Javascript
{
    "portaria": "Portaria SEPRT/ME 1406/2019", // texto simples
    "publicacao": "2019-12-16", // data
    "fatores": [
        {
          "mes": 7,  // int(2):  1-12
          "ano": 1994,  // int(4): 1 - 9999
          "fator": 7.94933  // float(10,2)
        }
    ]
}
```
Resposta:

> 200 | 401 | 403 | 404 | 406

### PATCH /v1/fatores/{fator_id}/
End-point para desativar e reativar um registro de portaria de fatores.

- Verificar se o usuário possui permissão para acessar este recurso ou retornar status-code 401
- Verificar se a {fator_id} informada existe na collection ou retornar status-code 404
- Validar o input ou retornar status-code 406
- Atualizar os dados na collection [fatores](https://github.com/GrupoBRA/Processos-Doc/wiki/FatoresModel)
  * adicionar um objeto ao final do array "*status*" com o valor informado no payload.

Header: 
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Body:
```Javascript
{
  "active": false
}
```
Resposta:

> 200 | 401 | 403 | 404 | 406

### GET /v1/fatores/ultimo/

- Verificar se o usuário possui permissão para acessar este recurso ou retornar status-code 401
- Pesquisar collection [fatores](https://github.com/GrupoBRA/Processos-Doc/wiki/FatoresModel), com a data de publicação mais recente, primeiro no oid do usurio, caso não exista nenhum registro, pesquisar no oid default(Grupo BRA)
- Listar o documento localizado de acordo com o modelo abaixo:

Header: 
> Authorizarion: Bearer {JWT}

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "id": "{snowflake_id}",
      "portaria": "Portaria SEPRT/ME 1406/2019",
      "publicacao": "2019-12-16",
      "fator": {
        "mes": 12,
        "ano": 2010,
        "fator": 7.94933
      }
    }
  }
}
```
Resposta:

> 200 | 401 | 403 | 404 
