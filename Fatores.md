# Fatores de atualização montária

### POST /v1/fatores/

- Verificar se o usuário possui permissão para acessar este recurso
- Validar o input ou retornar status-code 406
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
              "fator": 7.94933  // float(10,2)
            }
        ]
    }
```
Resposta:

> 201 | 401 | 403 | 404 | 405 | 406 | 409