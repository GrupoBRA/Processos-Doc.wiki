## Params

### POST /v1/ctc/params/

Adiciona um novo registro de parâmetros de CTC Avulsa para a Entidade

1. Verificar se existe na collection ["ctc_params"](https://github.com/GrupoBRA/Processos-Doc/wiki/CTCParams) um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

   * _Caso exista, retornar status code 409;_

2. Verificar se o usuário possui permissão para alteração deste recurso.

    * _Caso não possua, retornar status code 401;_

3. Atualizar o documento dos parâmetros da entidade, conforme os campos do payload.

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * 'ctc_orgao_destinatario' e 'ctc_fonte_informacao' sempre devem ser informados;

Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Body:
```Javascript
{
  "ctc_orgao_destinatario": "IPREV",
  "ctc_fonte_informacao": "SECRETARIA DE ADMINISTRAÇÃO",
  "ctc_url_homologacao": "https://iprev.maragogi.al.gov.br"
  "ctc_depto_responsavel": "DEPARTAMENTO DE RECURSOS HUMANOS",
  "ctc_depto_nome_responsavel": "(CARIMBO E ASSINATURA)",
  "ctc_orgao_responsavel": "SECRETARIA DE ADMINISTRAÇÃO",
  "ctc_orgao_nome_responsavel": "(CARIMBO E ASSINATURA)",
  "ctc_ug_nome_responsavel": "ANTONIO CONSELHEIRO",
  "emitida_por": "ANTONIO CONSELHEIRO"
}
```

Resposta:

> 201 | 401 | 403 | 404 | 406 |

### PATCH /v1/ctc/params/

Atualiza o registro de parâmetros de CTC Avulsa para a Entidade

1. Verificar se existe na collection ["ctc_params"](https://github.com/GrupoBRA/Processos-Doc/wiki/CTCParams) um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

   * _Caso não exista, retornar status code 405;_

2. Verificar se o usuário possui permissão para alteração deste recurso.

    * _Caso não possua, retornar status code 401;_

3. Atualizar o documento dos parâmetros da entidade, conforme os campos do payload.

Header:
> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Validação do body:

  * 'ctc_orgao_destinatario' e 'ctc_fonte_informacao' sempre devem ser informados;

Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Body:
```Javascript
{
  "ctc_orgao_destinatario": "IPREV",
  "ctc_fonte_informacao": "SECRETARIA DE ADMINISTRAÇÃO",
  "ctc_url_homologacao": "https://iprev.maragogi.al.gov.br"
  "ctc_depto_responsavel": "DEPARTAMENTO DE RECURSOS HUMANOS",
  "ctc_depto_nome_responsavel": "(CARIMBO E ASSINATURA)",
  "ctc_orgao_responsavel": "SECRETARIA DE ADMINISTRAÇÃO",
  "ctc_orgao_nome_responsavel": "(CARIMBO E ASSINATURA)",
  "ctc_ug_nome_responsavel": "ANTONIO CONSELHEIRO",
  "emitida_por": "ANTONIO CONSELHEIRO"
}
```

Resposta:

> 200 | 401 | 403 | 404 | 405 | 406 |
### GET /v1/ctc/params/

Lista os parâmetros de CTC Avulsa para a Entidade

1. Verificar se existe na collection ["ctc_params"](https://github.com/GrupoBRA/Processos-Doc/wiki/CTCParams) um documento com as chaves "oid" e "oeid" equivalentes às presentes no token do usuário;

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
      "ctc_orgao_destinatario": "IPREV",
      "ctc_fonte_informacao": "SECRETARIA DE ADMINISTRAÇÃO",
      "ctc_url_homologacao": "https://iprev.maragogi.al.gov.br",
      "ctc_depto_responsavel": "DEPARTAMENTO DE RECURSOS HUMANOS",
      "ctc_depto_nome_responsavel": "(CARIMBO E ASSINATURA)",
      "ctc_orgao_responsavel": "SECRETARIA DE ADMINISTRAÇÃO",
      "ctc_orgao_nome_responsavel": "(CARIMBO E ASSINATURA)",
      "ctc_ug_nome_responsavel": "ANTONIO CONSELHEIRO",
      "emitida_por": "ANTONIO CONSELHEIRO",
      "uupfid": "{snow_flake}",
      "data_hora": "2020-09-21 09:44:20"
    }
  }
}
```

Resposta:

> 200 | 401 | 403 | 404 |

