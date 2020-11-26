## Criação, administração e permissão de acesso à Entidade

### POST /v1/setting/entity/

Cria a entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário.

    * _Caso exista, retornar status code 409, pois uma entidade não pode ser duplicada;_

2. Inserir a entidade conforme o [modelo](https://github.com/GrupoBRA/Processos-Doc/wiki/EntityModel), registrando o usuário autor da requisição como administrador da entidade.

3. Enviar requisição adicional para o [end-point](https://github.com/GrupoBRA/Rh-Doc/wiki/Entity-Setting#post-v1settingentity), na RhAPI ignorando o retorno.

Header:
> Authorizarion: Bearer {JWT}

Body:
(empty)

Resposta:

> 201 | 403 | 409 

### PATCH /v1/setting/entity/

Atualiza a entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário.

    * _Caso não exista, retornar status code 404;_

2. Verificar se o usuário possui permissão para alteração deste recurso.

    * _Caso não possua, retornar status code 401;_

3. Atualizar o documento da entidade, conforme os campos do payload.

Header:
> Authorizarion: Bearer {JWT}

Body:
```Javascript
{
  "sigla": "PREV",
  "razao": "INSTITUTO DE PREVIDÊNCIA",
  "cnpj": "12345678900000"
}
```

Resposta:

> 200 | 401 |  404 | 409 


### GET /v1/setting/entity/

Lista os dados da entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;
  
    * _Não existindo, retornar status code 404;_
  
2. Verificar no documento localizado no passo 1, se o uupfid do token do usuário está no array "admin" e com status ativo;

    * _Caso contrário, retornar status code 401;_

3. Listar os dados do documento localizado no passo 1 conforme o exemplo abaixo. No caso do array access, listar apenas os registros que se encontram com status ativo e destes, apenas as sections para as quais o uupfid propietário esteja com status ativo.

4. Caso exista no array "access" um usuário ativo com a "section_id" "permissoes", este deve ser listado na posição 0(ZERO) do array abaixo e deve conter no mesmo nível da chave "uupfid", a chave "super_user" com valor true.



Header:
> Authorizarion: Bearer {JWT}
 
Resposta:

```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "created": {
        "uupfid": "66eda041f016cc30f4987170ff0f9d",
        "data_hora": "2018-03-30T00:00:00.000Z"
      },
      "meta":{
        "sigla": "PREV",
        "razao": "INSTITUTO DE PREVIDÊNCIA",
        "cnpj": "12345678900000",
        "uupfid": "{snow-flake-id}",
        "data_hora": "2018-03-30T00:00:00.000Z"
      },
      "admin": [
        {
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "created": {
            "uupfid": "66eda041f016cc30f4987170ff0f9d",
            "data_hora": "2018-03-30T00:00:00.000Z"
          },
          "updated": {
            "uupfid": "66eda041f016cc30f4987170ff0f9d",
            "data_hora": "2018-03-30T00:00:00.000Z"
          }
        }
      ],
      "access": [
        {
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "super_user": true,
          "sections": {
            "processo": {
              "value": "read|write",
              "updated": {
                "uupfid": "66eda041f016cc30f4987170ff0f9d",
                "data_hora": "2018-03-30T00:00:00.000Z"
               }
            }
          }
        }
      ],
      "gestores": [
        {
          "id": "{snow-flake-id}",
          "pf_id": "{snow-flake-id}",
          "cargo": "Diretor(a) Presidente",
          "active": true,
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      ],
      "logomarca": {
        "file_id": "01aba96c158400adf71a72b5c9c705.jpg",
        "url": "https://storage-alpha.onyxerp.com.br/01aba96c158400adf71a72b5c9c705.jpg",
        "uupfid": "66eda041f016cc30f4987170ff0f9d",
        "data_hora": "2018-03-30T00:00:00.000Z"
      },
      "legislacao": [
        {
          "lei": "EC 41/2003",
          "publicacao": "2003-12-31",
          "vigencia": "2004-01-01",
          "active": true,
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      ],
      "status": [
        {
          "id": "b76bd7",
          "nome": "DESATIVADO",
          "cor": "{6-digit-hex}",
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "data_hora": "2018-03-30T00:00:00.000Z"
        },
        {
          "id": "56a46d",
          "nome": "ABERTO",
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      ]
    }
  }
}
```
> 200 | 401 | 404

### POST /v1/setting/entity/admin/{uupfid}/

Registra um usuário como admin da entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;
  
    * _Não existindo, retornar status code 404;_
  
2. Verificar no documento localizado no passo 1, se o uupfid do token do usuário está no array "admin" e com status ativo;

    * _Caso contrário, retornar status code 401;_

3. Verificar no documento localizado no passo 1, se o "uupfid" informado na url está no array "admin" e com status ativo;

    * _Caso esteja, retornar status code 409;_

4. Inserir o "uupfid" informado na url no array "admin" do documento localizado no passo 1, conforme o [modelo](https://github.com/GrupoBRA/Processos-Doc/wiki/EntityModel).

Header:
> Authorizarion: Bearer {JWT}

Body:
(empty)

Resposta:

> 201 | 401 | 403 | 404 | 405 |

### DEL /v1/setting/entity/admin/{uupfid}/
Revoga a permissão de administrador de usuário da entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;
  
   * _Não existindo, retornar status code 404;_
  
2. Verificar no documento localizado no passo 1, se o uupfid do token do usuário está no array "admin" e com status ativo;

   * _Caso contrário, retornar status code 401;_

3. Verificar no documento localizado no passo 1, se o "uupfid" informado na url está no array "admin" e com status ativo;

   * _Caso não esteja, retornar status code 405;_

4. Verificar no documento localizado no passo 1, se o "uupfid" informado na url é o mesmo do token;

   * _Caso seja, retornar também status code 405;_

5. Desativar o registro referente ao "uupfid" informado na url.

Header:
> Authorizarion: Bearer {JWT}

Body:
(empty)

Resposta:

> 204 | 401 | 403 | 404 | 405 |

### POST /v1/setting/entity/access/{uupfid}/
Concede permissão de acesso a um usuário na entidade

> section_id: permissoes | access_level: write

1. Checar se o usuário possui permissão para esta operação de acordo estas [instruções](httpshttps://github.com/GrupoBRA/Processos-Doc/wiki/Permiss%C3%B5es).

    * _Caso não possua, retornar status code 401;_*

2. Recuperar na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

3. Verificar no documento localizado no passo 2, se para o "uupfid" informado na url existe um objeto no array "access", e se neste existe um objeto "section" com a "section_id" informada no payload e com status ativo;

   * _Caso exista, retornar status code 405;_

4. Se a "section_id" informada no payload for "permissoes", verificar no array "access" do documento localizado no passo 2 se existe algum usuário ativo com permissão de nível "write" para esta seção;

   * _Caso exista, retornar status code 409;_

5. Inserir o objeto "section" para o "uupfid" informado na url conforme o [exemplo](https://github.com/GrupoBRA/Processos-Doc/wiki/EntityModel).

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * Nenhum dos campos pode ser vazio;
  * O valor para o campo "section_id" deve ser um dos listados neste [end-point](https://github.com/GrupoBRA/Processos-Doc/wiki/Se%C3%A7%C3%B5es);
  * Os valores permitidos para o campo "access_level" são "read", "write" ou "none";
 
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;


Body:
```Javascript
{
    "section_id": "eventos",
    "access_level": "write"
}
```

Resposta:

> 201 | 401 | 403 | 404 | 405 | 406 | 409

### GET /v1/setting/entity/access/
Lista os usuários ativos da entidade

> section_id: permissoes | access_level: write

1. Checar se o usuário possui permissão para esta operação de acordo estas [instruções](https://github.com/GrupoBRA/Processos-Doc/wiki/Permiss%C3%B5es).

    * _Caso não possua, retornar status code 401;_*

2. Recuperar na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário e verificar se neste documento existe ao menos um registro ativo no array access;

     * _Caso não exista, retornar status code 404;_

3. Listar os dados do array "access" de acordo com o exemplo a seguir;

4. Caso exista no array "access" um usuário ativo com a "section_id" "permissoes", este deve ser listado na posição 0(ZERO) do array abaixo e deve conter no mesmo nível da chave "uupfid", a chave "super_user" com valor true.

Header:
> Authorizarion: Bearer {JWT}

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": [
      {
        "uupfid": "66eda041f016cc30f4987170ff0f9d",
        "super_user": true,
        "sections": {
          "processo": {
            "value": "read|write",
            "updated": {
              "uupfid": "66eda041f016cc30f4987170ff0f9d",
              "data_hora": "2018-03-30T00:00:00.000Z"
            }
          }
        }
      }
    ]
  }
}
```
> 200 | 401 | 403 | 404 

### PATCH /v1/setting/entity/access/{uupfid}/
Altera o nível de permissão de acesso concedida a um usuário na entidade

> section_id: permissoes | access_level: write

1. Checar se o usuário possui permissão para esta operação de acordo estas [instruções](https://github.com/GrupoBRA/Processos-Doc/wiki/Permiss%C3%B5es).

    * _Caso não possua, retornar status code 401;_*

2. Recuperar na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

3. Verificar no documento localizado no passo 1, se para o "uupfid" informado na url existe um objeto no array "access", e se neste existe um objeto "section" com a "section_id" informada no payload e com status ativo;

   * _Caso não exista, retornar status code 405;_

4. Se a “section_id” informada no payload for “permissoes”, verificar no array “access” do documento localizado no passo 2 se existe algum usuário ativo com permissão de nível “write” para esta seção;

   * _Caso exista, retornar status code 409;_

5. Atualizar o objeto "section" para o "uupfid" informado na url com o "access_level" informado no payload.

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * Nenhum dos campos pode ser vazio;
  * O valor para o campo "section_id" deve ser um dos listados neste [end-point](https://github.com/GrupoBRA/Processos-Doc/wiki/Se%C3%A7%C3%B5es);
  * Os valores permitidos para o campo "access_level" são "read", "write" ou "none";
 
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Body:
```Javascript
{
    "section_id": "eventos",
    "access_level": "write"
}
```

Resposta:

> 200 | 401 | 403 | 404 | 405 | 406 | 409

### DEL /v1/setting/entity/access/{uupfid}/
Desativa um usuário da entidade.

> section_id: permissoes | access_level: write

1. Checar se o usuário possui permissão para esta operação de acordo estas [instruções](https://github.com/GrupoBRA/Processos-Doc/wiki/Permiss%C3%B5es).

    * _Caso não possua, retornar status code 401;_*

2. Recuperar na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

3. Verificar no documento localizado no passo 2, se para o "uupfid" informado na url existe um objeto no array "access",

   * _Caso não exista, retornar status code 404;_

4. Verificar se o objeto localizado no passo 3 encontra-se com status ativo;

   * _Caso contrário, retornar status code 405;_

5. Desativar o registro referente ao "uupfid" informado na url.

Header:
> Authorizarion: Bearer {JWT}

Body:
(empty)

Resposta:

> 204 | 401 | 403 | 404 | 405

### GET /v1/setting/entity/user/

Lista os dados da entidade para todos os usuários

1. Checar se o usuário possui permissão para esta operação de acordo estas [instruções](https://github.com/GrupoBRA/Processos-Doc/wiki/Permiss%C3%B5es).

    * _Caso não possua, retornar status code 401;_*

2. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;
  
    * _Não existindo, retornar status code 404;_
  
3. Listar os dados do documento localizado no passo 1 conforme o exemplo abaixo. No caso do array access, listar apenas o ojeto section correspondente ao "uupfid" do token do usuário e deste listar somente as "sections" para as quais o "uupfid" propietário esteja com status ativo. Caso o "uupfid" não esteja presente no array "access" ou não possua nenhuma "section" ativa, listar um objeto vazio nesta posição.

Header:
> Authorizarion: Bearer {JWT}
 
Resposta:

```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "created": {
        "uupfid": "66eda041f016cc30f4987170ff0f9d",
        "data_hora": "2018-03-30T00:00:00.000Z"
      },
      "access": {
        "uupfid": "66eda041f016cc30f4987170ff0f9d",
        "sections": {
          "processos": {
            "access_level": {
              "value": "read|write",
              "updated": {
                "uupfid": "66eda041f016cc30f4987170ff0f9d",
                "data_hora": "2018-03-30T00:00:00.000Z"
              }
            }
          }
        }
      },
      "gestores": [
        {
          "pf_id": "inativos",
          "cargo": "Diretor(a) Presidente",
          "active": true,
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      ],
      "logomarca": {
        "file_id": "01aba96c158400adf71a72b5c9c705.jpg",
        "uupfid": "66eda041f016cc30f4987170ff0f9d",
        "data_hora": "2018-03-30T00:00:00.000Z"
      },
      "legislacao": [
        {
          "lei": "EC 41/2003",
          "publicacao": "2003-12-31",
          "vigencia": "2004-01-01",
          "active": true,
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      ],
      "status": [
        {
          "id": "b76bd7",
          "nome": "DESATIVADO",
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "data_hora": "2018-03-30T00:00:00.000Z"
        },
        {
          "id": "56a46d",
          "nome": "ABERTO",
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      ]
    }
  }
}
```
> 200|403|404

***

## Gestores que respondem pela Entidade

### POST /v1/setting/entity/gestores/

Adiciona um novo gestor responsável pela Entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

   * _Não existindo, retornar status code 404;_
  
2. Verificar no documento localizado no passo 1, se o uupfid do token do usuário está no array "admin" e com status ativo;

   * _Caso contrário, retornar status code 401;_

4. Inserir no array "gestores" um novo objeto com os dados informados.

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * Nenhum dos campos pode ser vazio;
  * O valor para o campo pf_id deve ser do tipo string;
  * O valor para o campo "cargo" deve conter apenas letras e/ou números;
 
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Body:
```Javascript
{
  "pf_id": "{snowflake_id}",
  "cargo": "Diretor(a) Presidente"
}
```

Resposta:

> 201 | 401 | 403 | 404 | 405 | 406 |

### GET /v1/setting/entity/gestores/

Lista todos os gestores responáveis pela Entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

   * _Não existindo, retornar status code 404;_

2. Verificar no documento localizado no passo 1, se o uupfid do token do usuário está no array "admin" e com status ativo;

   * _Caso contrário, retornar status code 401;_

3. Listar os objetos presentes no array "gestores", conforme o exemplo abaixo, caso não exista nenhuma, listar o array vazio. 

Header:
> Authorizarion: Bearer {JWT}

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": [
        {
          "id": "{snowflake_id}",
          "pf_id": "66eda041f016cc30f4987170ff0f9d"
          "cargo": "Diretor(a) Presidente",
          "active": true
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
    ]
  }
}
```
> 200 | 403 | 404 |

### PUT /v1/setting/entity/gestores/{gestor_id}/

Altera o nome, cargo e/ou a vigência de um gestor responsável pela Entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

   * _Não existindo, retornar status code 404;_
  
2. Verificar no documento localizado no passo 1, se o uupfid do token do usuário está no array "admin" e com status ativo;

   * _Caso contrário, retornar status code 401;_

3. Verificar no documento localizado no passo 1, se para o "gestor_id" informada na url existe um objeto no array "gestores";

   * _Caso não exista, retornar status code 405;_

3. Atualizar o objeto no array "gestores" correspondente à "gestor_id" informada na url com as informações recebidas no payload.

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * Todos os campos são opcionais, porém ao menos 1 deve ser informado;
  * O valor para o campo pf_id deve ser do tipo string;
  * O valor para o campo "cargo" deve conter apenas letras e/ou números;
  * O valor para o campo "avtive" deve ser do tipo boolean;

Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Body:
```Javascript
{
  "pf_id": "{snowflake_id}",
  "cargo": "Diretor(a) Presidente",
  "active": false
}
```

Resposta:

> 200 | 401 | 403 | 404 | 405 | 406 |

### DEL /v1/setting/entity/gestores/{gestor_id}/

Remove um gestor da lista de gestores responsáveis pela Entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

   * _Não existindo, retornar status code 404;_
  
2. Verificar no documento localizado no passo 1, se o uupfid do token do usuário está no array "admin" e com status ativo;

   * _Caso contrário, retornar status code 401;_

3. Verificar no documento localizado no passo 1, se para o "gestor_id" informada na url existe um objeto no array "gestores";

   * _Caso não exista, retornar status code 405;_

4. Remover do array de gestores o array informando na url


Resposta:

> 204 | 401 | 403 | 404 | 405
***

## Logomarca da Entidade

### POST /v1/setting/entity/logomarca/

Adiciona uma nova logomarca para a Entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

   * _Não existindo, retornar status code 404;_

2. Verificar no documento localizado no passo 1, se o uupfid do token do usuário está no array "admin" e com status ativo;

    * _Caso contrário, retornar status code 401;_

3. Inserir no array "logomarca" um novo objeto para o "file_id" informado.

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * Nenhum dos campos pode ser vazio;
  * O valor para o campo "file_id" e deve ser obtido através do upload de uma imagem para o [end-point](https://github.com/GrupoBRA/StorageAPI-Doc/wiki/Manipulando-documentos#post-v2uploadref_id) na StorageAPI;

Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Body:
```Javascript
{
  "file_id": "01aba96c158400adf71a72b5c9c705.jpg"
}
```

Resposta:

> 201 | 401 | 403 | 404 | 406 |

***

## Status de processo

### POST /v1/setting/entity/status/
Cria um novo status de processo para a entidade

> section_id: status | access_level: write

1. Checar se o usuário possui permissão para esta operação de acordo estas [instruções](httpshttps://github.com/GrupoBRA/Processos-Doc/wiki/Permiss%C3%B5es).

    * _Caso não possua, retornar status code 401;_*

2. Recuperar na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

3. Verificar no documento localizado no passo 2, se já existe um status com o mesmo "name" do informado no payload, com status ativo;

   * _Caso exista, retornar status code 409;_
   * _Caso esteja desativado, ele deve ser reativado;_

5. Inserir o objeto "status" conforme o [exemplo](https://github.com/GrupoBRA/Processos-Doc/wiki/EntityModel).

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * Nenhum dos campos pode ser vazio;
 
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;


Body:
```Javascript
{
    "nome": "BENEFÍCIO DEFERIDO",
    "cor": "{hex}"
}
```

Resposta:

> 201 | 401 | 403 | 404 | 405 | 406 | 409

### PATCH /v1/setting/entity/status/{status_id}/
Altera o nome de um status de processo da entidade

> section_id: status | access_level: write

1. Checar se o usuário possui permissão para esta operação de acordo estas [instruções](https://github.com/GrupoBRA/Processos-Doc/wiki/Permiss%C3%B5es).

    * _Caso não possua, retornar status code 401;_*

2. Recuperar na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

3. Verificar no documento localizado no passo 1, se para a "status_id" informado na url existe um objeto no array "status";

   * _Caso não exista, retornar status code 404;_

4. Ao tentar desativar os status "ABERTO" e "REMOVIDO";

   * _Retornar status code 405;_

5. Verificar no documento localizado no passo 2, se já existe um status com o mesmo "name" do informado no payload;

   * _Caso exista, retornar status code 409;_

6. Atualizar o objeto "status" para a "status_id" informada na url com o "nome" informado no payload.

7. Ao desativar um status, consultar se existem processos vinculados este, caso existam, esses processos devem ser movidos para o status "ABERTO";

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * Nenhum dos campos pode ser vazio;
 
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Body:
```Javascript
{
    "nome": "DEFERIDO",
    "cor": "{hex}",
    "active": true
}
```

Resposta:

> 200 | 401 | 403 | 404 | 405 | 406 | 409

# META DADOS DA ENTIDADE



### POST /v1/setting/entity/meta-data/

Inserir/atualiza os meta dados da entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário.

    * _Caso não exista, retornar status code 404;_

2. Atualizar o documento da entidade, conforme os campos do payload.

Header:
> Authorizarion: Bearer {JWT}

Body:
```Javascript
{
  "sigla": "PREV",
  "razao": "INSTITUTO DE PREVIDÊNCIA",
  "cnpj": "12345678900000"
}
```

Resposta:

> 201 | 400 | 404 | 406 


### GET /v1/setting/entity/meta-data/

Lista os meta dados da entidade, não retorna admins e acesso de usuários

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;
  
    * _Não existindo, retornar status code 404;_

2. Listar os dados do documento localizado no passo 1 conforme o exemplo abaixo. 

Header:
> Authorizarion: Bearer {JWT}
 
Resposta:

```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "created": {
        "uupfid": "66eda041f016cc30f4987170ff0f9d",
        "data_hora": "2018-03-30T00:00:00.000Z"
      },
      "meta":{
        "sigla": "PREV",
        "razao": "INSTITUTO DE PREVIDÊNCIA",
        "cnpj": "12345678900000",
        "uupfid": "{snow-flake-id}",
        "data_hora": "2018-03-30T00:00:00.000Z"
      },
      "gestores": [
        {
          "id": "{snow-flake-id}",
          "pf_id": "{snow-flake-id}",
          "cargo": "Diretor(a) Presidente",
          "active": true,
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      ],
      "logomarca": {
        "file_id": "01aba96c158400adf71a72b5c9c705.jpg",
        "url": "https://storage-alpha.onyxerp.com.br/01aba96c158400adf71a72b5c9c705.jpg",
        "uupfid": "66eda041f016cc30f4987170ff0f9d",
        "data_hora": "2018-03-30T00:00:00.000Z"
      }
    }
  }
}
```
> 200 | 404


## Gestores que respondem pela Entidade

### POST /v1/setting/entity/gestores/

Adiciona um novo gestor responsável pela Entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

   * _Não existindo, retornar status code 404;_
  
2. Verificar no documento localizado no passo 1, se o uupfid do token do usuário está no array "admin" e com status ativo;

   * _Caso contrário, retornar status code 401;_

4. Inserir no array "gestores" um novo objeto com os dados informados.

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * Nenhum dos campos pode ser vazio;
  * O valor para o campo pf_id deve ser do tipo string;
  * O valor para o campo "cargo" deve conter apenas letras e/ou números;
 
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Body:
```Javascript
{
  "pf_id": "{snowflake_id}",
  "cargo": "Diretor(a) Presidente"
}
```

Resposta:

> 201 | 401 | 403 | 404 | 406 |

### PUT /v1/setting/entity/gestores/{gestor_id}/

Altera o nome, cargo e/ou a vigência de um gestor responsável pela Entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

   * _Não existindo, retornar status code 404;_
  
2. Verificar no documento localizado no passo 1, se o uupfid do token do usuário está no array "admin" e com status ativo;

   * _Caso contrário, retornar status code 401;_

3. Verificar no documento localizado no passo 1, se para o "gestor_id" informada na url existe um objeto no array "gestores";

   * _Caso não exista, retornar status code 405;_

3. Atualizar o objeto no array "gestores" correspondente à "gestor_id" informada na url com as informações recebidas no payload.

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * Todos os campos são opcionais, porém ao menos 1 deve ser informado;
  * O valor para o campo pf_id deve ser do tipo string;
  * O valor para o campo "cargo" deve conter apenas letras e/ou números;
  * O valor para o campo "avtive" deve ser do tipo boolean;

Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Body:
```Javascript
{
  "pf_id": "{snowflake_id}",
  "cargo": "Diretor(a) Presidente",
  "active": false
}
```

Resposta:

> 200 | 401 | 403 | 404 | 405 | 406 |

### DEL /v1/setting/entity/gestores/{gestor_id}/

Remove um gestor da lista de gestores responsáveis pela Entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

   * _Não existindo, retornar status code 404;_
  
2. Verificar no documento localizado no passo 1, se o uupfid do token do usuário está no array "admin" e com status ativo;

   * _Caso contrário, retornar status code 401;_

3. Verificar no documento localizado no passo 1, se para o "gestor_id" informada na url existe um objeto no array "gestores";

   * _Caso não exista, retornar status code 405;_

4. Remover do array de gestores o array informando na url


Resposta:

> 204 | 401 | 403 | 404 | 405
***

## Logomarca da Entidade

### POST /v1/setting/entity/logomarca/

Adiciona uma nova logomarca para a Entidade

1. Verificar se existe na collection "entity" um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

   * _Não existindo, retornar status code 404;_

2. Verificar no documento localizado no passo 1, se o uupfid do token do usuário está no array "admin" e com status ativo;

    * _Caso contrário, retornar status code 401;_

3. Inserir no array "logomarca" um novo objeto para o "file_id" informado.

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * Nenhum dos campos pode ser vazio;
  * O valor para o campo "file_id" e deve ser obtido através do upload de uma imagem para o [end-point](https://github.com/GrupoBRA/StorageAPI-Doc/wiki/Manipulando-documentos#post-v2uploadref_id) na StorageAPI;

Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Body:
```Javascript
{
  "file_id": "01aba96c158400adf71a72b5c9c705.jpg"
}
```

Resposta:

> 201 | 401 | 403 | 404 | 406

***

## Legislação da entidade

### POST /v1/setting/entity/legislacao/

Cadastra uma nova lei para uma entidade
(EM HAVER)

Resposta:
> 201 | 400 | 401 | 403 | 404 | 406

### GET /v1/setting/entity/lgesilacao/

Lista todas as leis de uma entidade
(EM HAVER)
> 200 | 401 | 403 | 404 

### PUT /v1/setting/entity/legislacao/{legislacao_id}/

Altera uma conta lei de uma entidade
(EM HAVER)
Resposta:
> 200 | 400 | 401 | 403 | 404 | 406 

### DEL /v1/setting/entity/legislacao/{legislacao_id}/

Deleta uma lei de uma entidade

(EM HAVER)

Resposta:
> 204 | 401 | 403 | 404 | 405
