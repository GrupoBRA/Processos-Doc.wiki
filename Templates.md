
### POST /v1/configuracoes/template/
Cria um novo template de documento

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar se ja existe um template com o mesmo título(case-sensitive) para entidade do usuário, caso exista, retornar status-code 409
-   Validar o input ou retornar status-code 406
- Inserir o documento conforme o modelo [template](https://github.com/GrupoBRA/Processos-Doc/wiki/TemplateModel)
- Retorno conforme o exemplo

Header: 
> Authorizarion: Bearer {JWT}

Body: 
```Javascript
{
  "tipo": "auto|auto_input",
  "logomarca": true,
  "titulo": "Requerimento de documentação funcional",
  "content": "{long_text}"
}
```

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
	    "template_id": "{snow-flake-id}"
    }
  }
}
```
Satus-codes:
> 201 | 401 | 403 | 404 | 409

### GET /v1/configuracoes/template/search/{needle}/{offset}/{limit}/
Executa uma busca nos templates(campos 'titulo' e 'content') da entidade e lista os resultados de forma paginada

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Ao informar o valor 'all' para o parâmetro {needle}, retornar todos os documentos para a entidade do usuário
- Verificar se existe ao menos um template para ser listado com base na pesquisa do usuário, caso contrário, retornar status-code 404
- Retorno conforme o exemplo

Header: 
> Authorizarion: Bearer {JWT}

Resposta:

```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "templates": [
        {
          "template_id": "{snowflake_id}",
	  "tipo": "auto",
	  "logomarca": true,
	  "titulo": "Requerimento de documentação funcional",
          "active": true,
	  "uupfid": "{snowflake_id}",
	  "data_hora": "2018-03-30T00:00:00.000Z"
        }
      ],
      "total": 10,
      "next": false
    }
  }
}
```

Status-codes:
> 200 | 401 | 403 | 404

### GET /v1/configuracoes/template/default/search/{needle}/{offset}/{limit}/
End-point similar a [este](https://github.com/GrupoBRA/Processos-Doc/wiki/Templates#get-v1configuracoestemplatesearchneedleoffsetlimit), porém, a pesquisa deve ser feita entre os documentos do OID default "Grupo BRA", com status "ATIVO".

### POST /v1/configuracoes/template/clone/
Clona um registro de template do OID default(Grupo BRA) e insere na entidade do usuário.

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar se todos os template_ids informados no payload já existem na entidade default(Grupo BRA) ou retornar status-code 404, inserindo os que ainda não constarem na entidade
- Verificar se todos os templates já existem com o mesmo título(case-sensitive) para a entidade do usuário, caso sim, retornar status-code 409, inserindo os que não conflitarem
- Validar o input ou retornar status-code 406
- Clonar os registros dos {beneficio_ids} informados no payload para a entidade do usuário, copiando o ultimo registro de revisão e atualizando o uupfid e data_hora
- Retorno conforme o exemplo

Header: 
> Authorizarion: Bearer {JWT}

Body: 
```Javascript
{
  "template_ids": ["{snow-flake-id}", "{snow-flake-id}"]
}
```

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "template_ids": {
        "old_template_id": "new_template_id",
        "old_template_id": "new_template_id"
      }
    }
  }
}
```
Satus-codes:
> 201 | 401 | 403 | 404 | 406 | 409


### GET /v1/configuracoes/template/{template_id}/
Lista os dados de um template de documento específico

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Caso a {template_id} informada não exista na entidade do usuário, retornar status-code 404
- Limitar o número de registros no array 'revisões' a no máximo 50 itens, priorizando os mais recentes
- Retorno conforme o exemplo

Header: 
> Authorizarion: Bearer {JWT}

Resposta:

```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "template_id": "{snowflake_id}",
      "tipo": "auto",
      "logomarca": true,
      "titulo": "Requerimento de documentação funcional",
      "content": "{long_text}",
      "active": true,
      "uupfid": "{snowflake_id}",
      "data_hora": "2018-03-30T00:00:00.000Z",
      "revisoes": [
        {
          "id": "{3-bytes-hex}",
          "uupfid": "{snowflake_id}",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      ]
    }
  }
}
```

Status-codes:
> 200 | 401 | 403 | 404


### GET /v1/configuracoes/template/{template_id}/revisao/{revisao_id}/

Lista os dados de uma revisão específica de um template pela id.

 - Verificar se o usuário possui permissão para acessar este recurs, senão retornar status-code 401
 - Verificar se existe na collection template um registro para a id informada na url, senão retornar status-code 404
 - Verificar se o template localizado possui uma revisão com a id informada na url, senão retornar status-code 405
 - Retornar os dados conforme o exemplo abaixo:

Header:

> Authorizarion: Bearer {JWT}

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "template_id": "{snowflake_id}",
      "tipo": "auto",
      "logomarca": true,
      "titulo": "Requerimento de documentação funcional",
      "content": "{long_text}",
      "active": true,
      "uupfid": "{snowflake_id}",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  }
}
```

> 200 | 401 | 403 | 404

### PUT /v1/configuracoes/template/{template_id}/
Edita os dados de um template de documento

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Caso a {template_id} informada não exista na entidade do usuário, retornar status-code 404
- Caso o título tenha sido alterado em relação à revisão anterior deste template, verificar se ja existe um registro com o mesmo título(case-sensitive) para entidade do usuário, caso exista, retornar status-code 409
-   Validar o input ou retornar status-code 406
- Inserir o documento conforme o modelo [template](https://github.com/GrupoBRA/Processos-Doc/wiki/TemplateModel)
- Atualizar o documento de acordo com o payload

Header: 
> Authorizarion: Bearer {JWT}

Body: 
```Javascript
{
  "tipo": "auto|auto_input",
  "logomarca": true,
  "titulo": "Requerimento de documentação funcional",
  "content": "{long_text}"
}
```

Resposta:
> 201 | 401 | 403 | 404 | 409

### PATCH /v1/configuracoes/template/{template_id}/
Desativa e reativa um registro de template de documento

- Verificar se o usuário possui permissão para acessar este recurso ou retornar status-code 401
- Caso a {template_id} informada não exista na entidade do usuário, retornar status-code 404
- Validar o input ou retornar status-code 406
- Atualizar o documento encontrado, de acordo com o payload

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

### POST /v1/configuracoes/template/clone/
Clona um ou mais registros de template do OID default(Grupo BRA) e insere na entidade do usuário.

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar se a template_id informada no payload existe na entidade default(Grupo BRA) ou retornar status-code 404
- Verificar se ja existe um template com o mesmo título(case-sensitive) para entidade do usuário, caso exista, retornar status-code 409
- Validar o input ou retornar status-code 406
- Clonar os registros dos {template_id} informados no payload para a entidade do usuário, copiando apenas o último objeto do array "revisões".

Header:
> Authorizarion: Bearer {JWT}

Body:
```Javascript
{
  "template_id": [
    "{snow-flake-id}"
  ]
}
```

Resposta:

(empty)

Satus-codes:
> 201 | 401 | 403 | 404 | 409

### POST /v1/configuracoes/template/imprimir/
Imprime um template de forma avulsa, utilizado para imprimir documentos no simulador

- Verificar se existe algum template concatenando "doc_" com a flag informada no payload, pesquisando na entidade do usuário do token, caso não encontrado retornar status-code 404;
- Validar o input ou retornar status-code 406

Header:
> Authorizarion: Bearer {JWT}

Body:
```Javascript
{
  "pf_id": "{snow_flake}",
  "servidor_id": "{snow_flake}",
  "template_flag": "obrigatorios"
}
```

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "url_pdf": "{url}"
    }
  }
}
```

(empty)

Satus-codes:
> 200 | 401 | 403 | 404 | 406

