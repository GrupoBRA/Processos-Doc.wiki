## Listagem dos benefícios concedidos por uma entidade

### GET /v1/configuracoes/beneficios/{tipo}/
Lista todos os benefícios concedidos por uma entidade filtrando por tipo(aposentadoria/pensão)

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Recuperar todos os benefícios configurados para a entidade na collection "***[benefício](https://github.com/GrupoBRA/Processos-Doc/wiki/BeneficioModel)***" com status diferente de "DESATIVADO", conforme o Token do usuário e parâmetro tipo informado na url
- Filtrar somente os resultados da seguinte forma: 
   - aposentadoria: documentos que possuam ao menos 1(um) objeto no array "documentos_auto", 1(um) objeto no array "regras_elegibilidade.requirements" e 1(um) objeto no array "regras_calculo";
   - pensao: documentos que possuam ao menos 1(um) objeto no array "documentos_auto";
- Verificar se existe ao menos 1(um) registro a ser listado, senão retornar status-code 404
- Retornar os dados conforme o modelo abaixo:

Header:

> Authorizarion: Bearer {JWT}

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": [
      {
        "beneficio_id": "{snowflake_id}",
        "tipo_beneficio": "aposentadoria",
        "nome_beneficio": "Aposentadoria Compulsória",
        "author": {
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      }
    ]
  }
}
```

> 200 | 401 | 403 | 404


### POST /v1/configuracoes/beneficio/
Cria um novo registro de benefício.

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar se ja existe um benefício com o mesmo título(case-sensitive) para entidade do usuário, caso exista, retornar status-code 409
-   Validar o input ou retornar status-code 406
- Inserir o documento conforme o modelo [beneficio](https://github.com/GrupoBRA/Processos-Doc/wiki/BeneficioModel)
- Retorno conforme o exemplo

Header: 
> Authorizarion: Bearer {JWT}

Body: 
```Javascript
{
  "tipo": "aposentadoria|pensao",
  "nome_beneficio": "Aposentadoria Compulsória",
  "texto_legal": "Art. 40, § 1º, inciso II da Constituição Federal, de 05/10/1988"
  "classe_beneficio": "C"
}
```

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
	    "beneficio_id": "{snow-flake-id}"
    }
  }
}
```
Satus-codes:
> 201 | 401 | 403 | 404 | 409

### GET /v1/configuracoes/beneficio/search/{needle}/{offset}/{limit}/
Executa uma busca nos benefícios(campos 'nome_beneficio' e 'texto_legal') da entidade e lista os resultados de forma paginada.

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Ao informar o valor 'all' para o parâmetro {needle}, retornar todos os documentos para a entidade do usuário
- Verificar se existe ao menos um benefício para ser listado com base na pesquisa do usuário, caso contrário, retornar status-code 404
- Retorno conforme o exemplo

Header: 
> Authorizarion: Bearer {JWT}

Resposta:

```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "beneficios": [
        {
          "beneficio_id": "{snowflake_id}",
          "tipo": "aposentadoria",
          "nome_beneficio": "Aposentadoria Compulsória",
          "classe_beneficio": "R",
          "texto_legal": "Art. 40, § 1º, inciso II da Constituição Federal, de 05/10/1988",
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

### GET /v1/configuracoes/beneficio/default/search/{needle}/{offset}/{limit}/
End-point similar a [este](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios/_edit#get-v1configuracoesbeneficiosearchneedleoffsetlimit), porém, a pesquisa deve ser feita entre os documentos do OID default "Grupo BRA", com status "ATIVO".

### POST /v1/configuracoes/beneficio/clone/
Clona benefícios em massa do OID default(Grupo BRA) e insere na entidade do usuário.

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar se todos os beneficio_ids informados no payload existem na entidade default(Grupo BRA) ou retornar status-code 404, inserindo os que não existirem
- Verificar na entidade do usuário se já existe beneficio com o mesmo título(case-sensitive) para todos os beneficios informados, caso exista, retornar status-code 409, inserindo os beneficios que não conflitarem
- Validar o input ou retornar status-code 406
- Clonar o registro dos {beneficio_ids} informado no payload para a entidade do usuário, copiando apenas os seguintes campos:
   * "tipo_beneficio"
   * "nome_beneficio"
   * "texto_legal"
   * "classe_beneficio"
   * "regras_elegibilidade"
   * "regras_calculo"
- Retorno conforme o exemplo

Header: 
> Authorizarion: Bearer {JWT}

Body: 
```Javascript
{
  "beneficio_ids": [
    "{snow-flake-id}",
    //...
  ]
}
```

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
       "beneficio_ids":{
          "{old_beneficio_id}": "new_beneficio_id",
          "{old_beneficio_id}": "new_beneficio_id"
       }
    }
  }
}
```
Satus-codes:
> 201 | 401 | 403 | 404 | 406 | 409

### GET /v1/configuracoes/beneficio/{beneficio_id}/
Lista os dados de um benefício específico

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Caso a {beneficio_id} informada não exista na entidade do usuário, retornar status-code 404
- Retorno conforme o exemplo

Header: 
> Authorizarion: Bearer {JWT}

Resposta:

```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "beneficio_id": "{snowflake_id}",
      "tipo": "aposentadoria",
      "nome_beneficio": "Aposentadoria Compulsória",
      "texto_legal": "Art. 40, § 1º, inciso II da Constituição Federal, de 05/10/1988",
      "classe_beneficio": "C",
      "uupfid": "{snowflake_id}",
      "data_hora": "2018-03-30T00:00:00.000Z",
      "documentos_auto": [
        {
          "titulo": "requerimento de documentação funcional",
          "template_id": "{snowflake_id}",
          "obrigatorio": true,
          "active": true,
          "uupfid": "{snowflake_id}",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      ],
      "regras_elegibilidade": {
        "regra": "Aposentadoria por Idade",
        "data_lei": "2020-02-05",
        "requirements": [
          {
            "exclusiva_professor": false,
            "idade": {
              "h": 65,
              "m": 62,
              "progressao": {
                "data_inicio": null,
                "limite_h": 0,
                "limite_m": 0,
                "fator": 0
              }
            },
            "tempo_contribuicao": {
              "h": 25,
              "m": 25,
              "progressao": {
                "data_inicio": null,
                "limite_h": 0,
                "limite_m": 0,
                "fator": 0
              }
            },
            "tempo_servico_publico": {
              "h": 10,
              "m": 10,
              "progressao": {
                "data_inicio": null,
                "limite_h": 0,
                "limite_m": 0,
                "fator": 0
              }
            },
            "tempo_cargo": {
              "h": 5,
              "m": 5,
              "progressao": {
                "data_inicio": null,
                "limite_h": 0,
                "limite_m": 0,
                "fator": 0
              }
            },
            "redutor_professor": [
              {
                "parametro": "IDADE",
                "valores": {
                  "h": 5,
                  "m": 5,
                  "progressao": {
                    "limite_h": 0,
                    "limite_m": 0,
                    "fator": 0
                  }
                }
              },
              {
                "parametro": "CONTRIBUICAO",
                "valores": {
                  "h": 5,
                  "m": 5,
                  "progressao": {
                    "limite_h": 0,
                    "limite_m": 0,
                    "fator": 0
                  }
                }
              }
            ],
            "transicao_data": {
              "parametro_data": null,
              "valores": {
                "h": null,
                "m": null
              }
            },
            "tempo_condicao": {
              "parametro": null,
              "valores": {
                "h": 0,
                "m": 0,
                "progressao": {
                  "data_inicio": null,
                  "limite_h": 0,
                  "limite_m": 0,
                  "fator": 0
                }
              }
            },
            "pontuacao": {
              "parametros_soma": [],
              "valores": {
                "h": 0,
                "m": 0,
                "progressao": {
                  "data_inicio": null,
                  "limite_h": 0,
                  "limite_m": 0,
                  "fator": 0
                }
              }
            },
            "pedagio": {
              "parametro": null,
              "fator": 0.0,
              "parametro_data": null
            }
          }
        ]
      },
      "regras_calculo": [
        {
          "id": "{3-byte-hex}",
          "descricao": "60% da méia + 2% ao ano > 20 anos de contribuição",
          "tipo": "media",
          "requerimentos":{
            "default": true,
            "transicao_data": { // or null
              "parametro_data": "DATA_ADMISSAO",
              "valores": {
                "h": "2003-12-31",
                "m": "2003-12-31"
              }
            },
            "parametro": {  // or null
              "nome": "INCAPACITADO_EM_ATIVIDADE",
              "valor": true
            },
            "idade": {  // or null
              "h": 65,
              "m": 62
            }
          },
          "passos": [
            {
              "tipo": "media",
              "media": 60
            },
            {
              "tipo": "bonus",
              "bonus": {
                "parametro": "contribuicao",
                "min": 21,
                "max": null,
                "bonus": 2,
                "unidade": 1
              }
            },
            {
              "tipo": "media_maiores",
              "media": 80,
              "proporcionalidade": 10950,
              "invalidez": false
            },
            {
              "tipo": "paridade"
            },
            {
              "tipo": "integralidade_invalidez"
            }
          ]
        }
      ]
    }
  }
}
```

Status-codes:
> 200 | 401 | 403 | 404

### PATCH /v1/configuracoes/beneficio/{beneficio_id}/meta/
Altera as informações básicas de um benefício

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar se existe um documento para a {beneficio_id} informada na entidade do usuário ou retornar status-code 404
- Caso o nome tenha sido alterado em relação ao anterior, verificar se ja existe um benefício com o mesmo título(case-sensitive) para entidade do usuário, caso exista, retornar status-code 409
- Validar o input ou retornar status-code 406
- Atualizar o documento

Header: 
> Authorizarion: Bearer {JWT}

Body: 
```Javascript
{
  "nome_beneficio": "Aposentadoria Compulsória",
  "texto_legal": "Art. 40, § 1º, inciso II da Constituição Federal, de 05/10/1988"
  "classe_beneficio": "C"
}
```
Satus-codes:
> 200 | 401 | 403 | 404 | 406 | 409

### PATCH /v1/configuracoes/beneficio/{beneficio_id}/
Desativa e reativa um benefício

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar se existe um documento para a {beneficio_id} informada na entidade do usuário ou retornar status-code 404
- Validar o input ou retornar status-code 406
- Atualizar o documento, de acordo com o payload

Header: 
> Authorizarion: Bearer {JWT}

Body: 
```Javascript
{
  "active": false
}
```
Satus-codes:
> 200 | 401 | 403 | 404 | 406 | 409

***

## Documentos Automáticos

### POST /v1/configuracoes/beneficio/{beneficio_id}/docs-auto/
Insere um novo registro na lista de documentos automáticos de um benefício

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Caso a {beneficio_id} informada não exista na entidade do usuário, retornar status-code 404
- Caso a {template_id} informada já esteja no array "documentos_auto" e com status ativo, retornar status-code 409
-   Validar o input ou retornar status-code 406
- Inserir os dados do template selecionado no array "documentos_auto" do documento localizado ou reativá-lo, caso este já exista no array e esteja com status desativado

Header: 
> Authorizarion: Bearer {JWT}

Body: 
```Javascript
{
  "template_id": "{snow-flake-id}",
  "obrigatorio": true
}
```

Resposta:
> 201 | 401 | 403 | 404 | 409

### PATCH /v1/configuracoes/beneficio/{beneficio_id}/docs-auto/{template_id}/
Atualiza os dados de um registro da lista de documentos automáticos de um benefício

-   Verificar se o usuário possui permissão para acessar este recurso ou retornar status-code 401
- Verificar se a {beneficio_id} informada existe na collection ou retornar status-code 404
- Verificar se a {template_id} informada existe na collection ou retornar status-code 405
- Validar o input ou retornar status-code 406
- Atualizar o documento encontrado, de acordo com o payload

Header:

> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Body:
```Javascript
{
  "active": false,
  "obrigatorio": false
}
```
Resposta:

> 200 | 401 | 403 | 404 | 406


### DELETE /v1/configuracoes/beneficio/{beneficio_id}/docs-auto/{template_id}/

Remove um registro da lista de documentos automáticos de um benefício

-   Verificar se o usuário possui permissão para acessar este recurso ou retornar status-code 401
-   Verificar se a {beneficio_id} informada existe na collection ou retornar status-code 404
-   Verificar se a {template_id} informada existe na collection ou retornar status-code 405
- Remover o registro do {template_id} informado do array "documentos_auto" do documento localizado no passo 2.

Header:

> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Body:
(empty)
Resposta:

> 204 | 401 | 403 | 404 | 405 | 406


***

## Regras de Aplicabilidade 

### POST /v1/configuracoes/beneficio/{beneficio_id}/regra/

Atualiza os meta-dados do objeto "regras_elegibilidade" de um beneficio

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Caso a {beneficio_id} informada não exista na entidade do usuário, retornar status-code 404
- Validar o input ou retornar status-code 406
- Inserir os dados do payload no objeto "regras_elegibilidade" do documento localizado, caso este ainda não exista ou atualizá-lo ***in-place*** sobreescrevendo os valores existentes.
- Todos os "*[requirements](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#requirementos-de-aplicabilidade)*" do objeto "regras_elegibilidade" devem ser inicializados e salvos com os seus respectivos valores *default*, já determinados no model.

Header:

> Authorizarion: Bearer {JWT}

Body:
```Javascript
{
  "regra": "Aposentadoria por Idade",
  "data_lei": "2020-01-20",
}
```

Resposta:

> 201 | 401 | 403 | 404 | 409

### POST /v1/configuracoes/beneficio/{beneficio_id}/regra/requirement/

Insere um novo objeto no array "requerimentos" da regra de um benefício.

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Caso a {beneficio_id} informada não exista na entidade do usuário, retornar status-code 404
- Validar o input ou retornar status-code 406
- Inserir os dados do payload no objeto da última posição do array "*requirements*" do objeto "regras_elegibilidade" do documento localizado.
- Inserir todos os "*requirements*" que forem informados.
- [Requirements](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#requirementos-de-aplicabilidade) suportados e suas especificações

Header:

> Authorizarion: Bearer {JWT}

Body:

```Javascript
{
  "exclusiva_professor": false,
  "idade": {
    "h": 55,
    "m": 60,
    "progressao": {
      "data_inicio": null,
      "limite_h": 65,
      "limite_m": 60,
      "fator": 1
    }
  }
  //tempo_contribuicao, tempo_servico_publico etc
}
```

Resposta:

> 201 | 401 | 403 | 404 | 409

### PATCH /v1/configuracoes/beneficio/{beneficio_id}/regra/requirement/

Edita os dados de um objeto no array "requirements" do objeto regras_elegibilidade" de um beneficio.

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Caso a {beneficio_id} informada não exista na entidade do usuário, retornar status-code 404
- Validar o input ou retornar status-code 406
- Inserir os dados do payload no objeto da última posição do array "*requirements*" do objeto "regras_elegibilidade" do documento localizado, *in-place*.
- Atualizar todos os "*requirements*" que forem informados.

Header:

> Authorizarion: Bearer {JWT}

Body:

```Javascript
{
  "exclusiva_professor": true,
  "idade": {
    "h": 50,
    "m": 55,
    "progressao": {
      "data_inicio": null,
      "limite_h": 65,
      "limite_m": 60,
      "fator": 1
    }
  }
  //tempo_contribuicao, tempo_servico_publico etc
}
```

Resposta:

> 200 | 401 | 403 | 404 | 409

### DELETE /v1/configuracoes/beneficio/{beneficio_id}/regra/requirement/{requirement_id}/

Reseta os dados de um objeto no array "requirements" do objeto regras_elegibilidade" de um beneficio.

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Caso a {beneficio_id} informada não exista na entidade do usuário, retornar status-code 404
- Validar o input ou retornar status-code 406
- Resetar os dados do objeto(*requirement_id*) da última posição do array "*requirements*" do objeto "regras_elegibilidade" do documento localizado, *in-place*.

Header:

> Authorizarion: Bearer {JWT}

Body:
(empty)

Resposta:
> 204 | 401 | 403 | 404 | 409

***
## Regras de Cálculo


### POST /v1/configuracoes/beneficio/{beneficio_id}/calculo/
Insere um novo registro no array "regras_calculo" de um beneficio

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar **status-code 401**
- Caso a {beneficio_id} informada não exista na entidade do usuário, retornar **status-code 404**
- Validar o input ou retornar **status-code 412**
- Inserir o objeto informado no payload na collection conforme o exemplo em [BeneficioModel](https://github.com/GrupoBRA/Processos-Doc/wiki/BeneficioModel) e as seguintes restrições:
   * O primeiro objeto do array "regras_calculo" deve ter a combinação "default: true" no seu objeto "requirements";
   * Apenas o primeiro objeto do array "regras_calculo" deve ter a combinação citada item anterior;
   * Retornar 412 caso alguma das restrinções não seja atendida

Header:

> Authorizarion: Bearer {JWT}
> Content-Checksum: {sha1-payload}

Validação do input
  * No array "passos", ao menos um objeto dos tipos "media" ou "paridade" deve estar presente;
  * O objeto do tipo "bonus" não pode ser o único do array;
  * Quando presente, o tipo "paridade" deve ser o único objeto do array;
  * Listas com os [requerimentos](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#regras-de-c%C3%A1lculo---requirementos) e [tipos de passos](https://github.com/GrupoBRA/Processos-Doc/wiki/Benefícios#regras-de-cálculo---tipos-de-cálculo) suportados; 

Body:
```Javascript
{
  "descricao": "60% da méia + 2% ao ano > 20 anos de contribuição",
  "tipo": "media",
  "requerimentos": {
    "default": true
  },
  "passos": [
    {
      "tipo": "media",
      "media": 60
    },
    {
      "tipo": "bonus",
      "bonus": {
        "parametro": "TEMPO_CONTRIBUICAO_ANOS",
        "min": 20,
        "max": null,
        "bonus": 2,
        "unidade": 1
      }
    },
    {
      "tipo": "paridade"
    }
  ]
}
```

Status-codes:
> 201 | 404 | 405 | 406 | 409

### PUT /v1/configuracoes/beneficio/{beneficio_id}/calculo/{regra_calculo_id}/
Edita os dados de um registro no array "regras_calculo" de um beneficio

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar **status-code 401**
- Caso a {beneficio_id} informada não exista na entidade do usuário, retornar **status-code 404**
- Verificar se no array "regras_calculo" do documento localizado no passo anterior existe um objeto com a id igual a informada em *regra_calculo_id* da url, senão retornar **status-code** 405
- Validar o input de acordo com as mesmas regras do POST ou retornar **status-code 412**
- Atualizar o objeto localizado *in-place*.

Header:

> Authorizarion: Bearer {JWT}
> Content-Checksum: {sha1-payload}

Validação do input
  * No array "passos", ao menos um objeto dos tipos "media" ou "paridade" deve estar presente;
  * O objeto do tipo "bonus" não pode ser o único do array;
  * Quando presente, o tipo "paridade" deve ser o único objeto do array;
  * Listas com os [requerimentos](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#regras-de-c%C3%A1lculo---requirementos) e [tipos de passos](https://github.com/GrupoBRA/Processos-Doc/wiki/Benefícios#regras-de-cálculo---tipos-de-cálculo) suportados; 

Body:
```Javascript
{
  "descricao": "60% da méia + 2% ao ano > 20 anos de contribuição",
  "tipo": "media",
  "requerimentos": {
    "default": true
  },
  "passos": [
    {
      "tipo": "media",
      "media": 60
    },
    {
      "tipo": "bonus",
      "bonus": {
        "parametro": "TEMPO_CONTRIBUICAO_ANOS",
        "min": 20,
        "max": null,
        "bonus": 2,
        "unidade": 1
      }
    },
    {
      "tipo": "paridade"
    }
  ]
}
```

Status-codes:
> 200 | 404 | 405 | 406 

### PATCH /v1/configuracoes/beneficio/{beneficio_id}/calculo/{regra_calculo_id}/
Edita apenas o campo "descrição" de um registro no array "regras_calculo" de um beneficio

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar **status-code 401**
- Caso a {beneficio_id} informada não exista na entidade do usuário, retornar **status-code 404**
- Verificar se no array "regras_calculo" do documento localizado no passo anterior existe um objeto com a id igual a informada em *regra_calculo_id* da url, senão retornar **status-code** 405
- Validar o input ou retornar **status-code 406**
- Atualizar o objeto localizado *in-place*.

Header:

> Authorizarion: Bearer {JWT}
> Content-Checksum: {sha1-payload}

Validação do input
  * O campo descrição deve ser uma string com 3 ou mais caracteres; 

Body:
```Javascript
{
  "descricao": "60% da méia + 2% ao ano > 20 anos de contribuição"
}
```

Status-codes:
> 200 | 404 | 405 | 406 

### DELETE /v1/configuracoes/beneficio/{beneficio_id}/calculo/{regra_calculo_id}/
Remove um registro no array "regras_calculo" de um beneficio

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar **status-code 401**
- Caso a {beneficio_id} informada não exista na entidade do usuário, retornar **status-code 404**
- Verificar se no array "regras_calculo" do documento localizado no passo anterior existe um objeto com a id igual a informada em *regra_calculo_id* da url, senão retornar **status-code** 405
- Remover o objeto localizado do array.

Header:

> Authorizarion: Bearer {JWT}

Body:
(empty)

Status-codes:
> 204 | 404 | 405 | 406 

## Requirementos de Aplicabilidade

> Regra de aplicação exclusiva a professores
```Javascript
{
  "exclusiva_professor": false,
}
```

> Requisitos mínimos de idade
```Javascript
{
  "idade": {
    "h": 65,
    "m": 62,
    "progressao": {
      "data_inicio": null,
      "limite_h": 0,
      "limite_m": 0,
      "fator": 0
    }
  }
}
```

> Requisitos mínimos de tempo de contribuição
```Javascript
{
  "tempo_contribuicao": {
    "h": 25,
    "m": 25,
    "progressao": {
      "data_inicio": null,
      "limite_h": 0,
      "limite_m": 0,
      "fator": 0
    }
  }
}
```

> Requisitos mínimos de tempo de contribuição no serviço público
```Javascript
{
  "tempo_servico_publico": {
    "h": 10,
    "m": 10,
    "progressao": {
      "data_inicio": null,
      "limite_h": 0,
      "limite_m": 0,
      "fator": 0
    }
  }
}
```

> Requisitos mínimos de tempo no cargo em que se dará a aposentadoria
```Javascript
{
  "tempo_cargo": {
    "h": 5,
    "m": 5,
    "progressao": {
      "data_inicio": null,
      "limite_h": 0,
      "limite_m": 0,
      "fator": 0
    }
  }
}
```

> Redutores de tempo dos requisitos para professores
```Javascript
{
  "redutor_professor": [
    {
      "parametro": "IDADE",
      "valores": {
        "h": 5,
        "m": 5,
        "progressao": {
          "limite_h": 0,
          "limite_m": 0,
          "fator": 0
        }
      }
    },
    {
      "parametro": "CONTRIBUICAO",
      "valores": {
        "h": 5,
        "m": 5,
        "progressao": {
          "limite_h": 0,
          "limite_m": 0,
          "fator": 0
        }
      }
    }
  ]
}
```

> Especificações para regras de transição. Ex: data de ingresso anterior  ou igual à 2003-12-31(EC 41/2003)

```Javascript
{
  "transicao_data": {
    "parametro_data": null,
    "valores": {
      "h": null,
      "m": null
    }
  }
}
```

> Requisitos mínimos de tempo em uma determinada condição. Ex: Em exercício por 20 anos ou mais sendo Portador de Deficiência Grave.

```Javascript
{
  "tempo_condicao": {
    "parametro": null,
    "valores": {
      "h": 0,
      "m": 0,
      "progressao": {
        "data_inicio": null,
        "limite_h": 0,
        "limite_m": 0,
        "fator": 0
      }
    }
  }
}
```

> Especificação de pontuação para elegibilidade de modo que X anos de tempo de contribuição, mais Y anos de idade, deve ser igual ou maior a Z pontos. Ex: 30 anos de contribução, 55 anos de idade igual a 85 pontos.
```Javascript
{
  "pontuacao": {
    "parametros_soma": [],
    "valores": {
      "h": 0,
      "m": 0,
      "progressao": {
        "data_inicio": null,
        "limite_h": 0,
        "limite_m": 0,
        "fator": 0
      }
    }
  }
}
```

> Especificação de pedágio para elegebilidade.
```Javascript
{
  "pedagio": {
    "parametro": null,
    "fator": 0,
    "bonus_pre_pedagio": {
      "h": null,
      "m": null,
    },
    "parametro_data": null
  }
}
```

> Especificações para data limite de implementação do direito de se aposentar por determinada regra. Ex: Todos os requisitos de uma determinada regra devem ter sido alcançados até 2019-11-12(EC 103/2019)

```Javascript
{
  "data_limite": {
    "h": null,
    "m": null
  }
}
```

## Regras de Cálculo - Requirementos

> Indica que esta é a regra de cálculo padrão para o benefício
```Javascript
{
  "default": true
}
```

> Indica que esta é a regra de cálculo é aplicável somente a servidores que ingressaram até as dadas especificadas no objeto "valores"
```Javascript
{
  "transicao_data": {
    "parametro_data": "DATA_ADMISSAO",
    "valores": {
      "h": "2003-12-31",
      "m": "2003-12-31"
    }
  }
}
```

> Indica que esta é a regra de cálculo é aplicável somente a servidores que possuem o valor para o parâmetro informado igual ao descrito no campo "valor".
```Javascript
{
  "parametro": {
    "nome": "INCAPACITADO_EM_ATIVIDADE",
    "valor": true
  }
}
```

> Indica que esta é a regra de cálculo é aplicável somente a servidores que possuem idade igual ou superior ao informado no campo dos seus respctivos sexos.
```Javascript
{
  "idade": {
    "h": 65,
    "m": 62
  }
}
```

## Regras de Cálculo - Tipos de Cálculo

> Média simples das remunerações de contribuição.
```Javascript
{
  "tipo": "media",
  "media": 60
}
````

> Média das maiores(%) remunerações de contribuição, podendo-se aplicar proporcionalidade da média, cálculo de invalidez considerando doenças graves e/ou doenças do trabalho e invalidez em decorrência da atividade exercida(invalidez), utilizando cálculo do Art. 40 da CEF.
```Javascript
{
  "tipo": "media_maiores",
  "media": 80,
  "redutor_art2_ec41": false
  "proporcionalidade": 10950,
  "invalidez": true
}
````

> Bônus a ser aplicado sobre a média, de acordo com o parâmetro e os valores do servidor para este.
```Javascript
{
  "tipo": "bonus",
  "bonus": {
    "parametro": "TEMPO_CONTRIBUICAO_ANOS",
    "min": 20,
    "max": null,
    "bonus": 2,
    "unidade": 1
  }
}
````

> Integralidade da última remuneração em caso de doenças graves e/ou doenças do trabalho e invalidez em decorrência da atividade exercida.
```Javascript
{
  "tipo": "integralidade_invalidez"
}

```

> Última remuneração de contribuição.
```Javascript
{
  "tipo": "paridade"
}
```
