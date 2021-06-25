## Workflow

### POST /v1/setting/entity/workflow/

Insere/Altera as informações de um registro de workflow da Entidade

1. Verificar se o usuário possui permissão para alteração deste recurso.

    * _Caso não possua, retornar status code 401;_

3. Criar ou Atualizar o documento do workflow da entidade, conforme os campos do payload.

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * Ao menos um objeto deve ser informado no array "workflow";
  * O campo "status_id" deve sempre estar preenchido;
  * O array "templates" é opcional, deve ser informado com o valor array vazio, quando nenhum template_id for informado;
  * Todos os template_ids informados no array templates devem estar registrados na collection [template](https://github.com/GrupoBRA/Processos-Doc/wiki/TemplateModel) vinculado ao oid e oeid da entidade;

Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Body:
```Javascript
{
  "workflow": [
    {
      "status_id": "{3-bytes-hex}",
      "templates": [
        "{snowflake-id}",
        "{snowflake-id}"
      ]
    }
  ]
}
```
Resposta:

> 201 | 401 | 403 | 404 | 406 |

## Params

### GET /v1/setting/entity/workflow/

Lista as informações de um registro de workflow da Entidade

1. Verificar se existe na collection ["workflow"](https://github.com/GrupoBRA/Processos-Doc/wiki/WorkflowModel) um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

   * _Caso não exista, retornar status code 404;_

2. Verificar se o usuário possui permissão para acesso a este recurso.

    * _Caso não possua, retornar status code 401;_

3. Retornar os dados conforme o exemplo.

Header:
> Authorizarion: Bearer {JWT}


Body:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "workflow": [
        {
          "status_id": "{3-bytes-hex}",
          "templates": [
            "{snowflake-id}",
            "{snowflake-id}"
          ]
        },        
        {
          "status_id": "{3-bytes-hex}",
          "templates": [
            "{snowflake-id}",
            "{snowflake-id}"
          ]
        }
      ]
    }
  }
}
```

Resposta:

> 200 | 401 | 403 | 404 |
