# Todas as regras para um servidor


## POST /v1/simulador/
Simula todas as regras para um determinado servidor

- Verificar se o usuário possui permissão para acessar este recurs, senão retornar status-code 401
- A combinação pf_id + servidor_id deve ser válida e ambos devem estar vinculados a entidade do usuário ou retornar status-code 404.
- Somente os benefícios de classe(classe_beneficio) "C, T, R, PP" devem ser  simulados de fato, os demais devem ser apenas listados com todos um objeto vazio({}) no campo "simulacao" para exibição.
- Ao simular, os benefícios que possuem o requerimento "exclusiva_professor" só podem ser incluídos na simulação e no retorno se o servidor for titular de cargo compatível.
- Executar a simulação e retornar o resultado conforme o exemplo:


Body:
```Javascript
{
  "pf_id": "{snowflake-id}",
  "servidor_id": "{snowflake-id}",
  "data_simulacao": "YYYY-MM-DD"
}
```

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": [
      {
        "beneficio_id": "{snowflake-id}",
        "nome_beneficio": "Aposentadoria Compulsória",
        "texto_legal": "Art. 40, § 1º, inciso II da Constituição Federal, de 05/10/1988",
        "classe_beneficio": "C",
        "simulacao": {
          "elegivel": true,
          "resultado": false,
          "data_previsao": "2056-02-05",  // Null quando inelegível
          "data_transicao": null,
          "exclusiva_magisterio": false,
          "proventos": 1100.00  // Null quando a simulação de proventos estiver indisponível
        }
      }
    ]
  }
}
```
> 200 | 403 | 400 | 406 

## POST /v1/simulador/external-access/
Simula todas as regras para um determinado servidor, usando o token de usuário social

- Verificar se o pf_id e servidor_id informados são do usuário do token, senão retornar status-code 401
- A combinação pf_id + servidor_id deve ser válida e ambos devem estar vinculados a entidade do usuário ou retornar status-code 404.
- Somente os benefícios de classe(classe_beneficio) "C, T, R, PP" devem ser  simulados de fato, os demais devem ser apenas listados com todos um objeto vazio({}) no campo "simulacao" para exibição.
- Ao simular, os benefícios que possuem o requerimento "exclusiva_professor" só podem ser incluídos na simulação e no retorno se o servidor for titular de cargo compatível.
- Executar a simulação e retornar o resultado conforme o exemplo:


Body:
```Javascript
{
  "pf_id": "{snowflake-id}",
  "servidor_id": "{snowflake-id}",
  "data_simulacao": "YYYY-MM-DD"
}
```

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": [
      {
        "beneficio_id": "{snowflake-id}",
        "nome_beneficio": "Aposentadoria Compulsória",
        "texto_legal": "Art. 40, § 1º, inciso II da Constituição Federal, de 05/10/1988",
        "classe_beneficio": "C",
        "simulacao": {
          "elegivel": true,
          "resultado": false,
          "data_previsao": "2056-02-05",  // Null quando inelegível
          "data_transicao": null,
          "exclusiva_magisterio": false,
          "proventos": 1100.00  // Null quando a simulação de proventos estiver indisponível
        }
      }
    ]
  }
}
```
> 200 | 403 | 400 | 401 | 406 

## POST /v1/simulador/print/

Imprime os relatórios de simulação de uma determinada regra para um determinado servidor.

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- A combinação pf_id + servidor_id deve ser válida e ambos devem estar vinculados a entidade do usuário ou retornar status-code 404.
- O beneficio_id informado deve ser válido e estar vinculado à entidade do usuário ou retornar status-code 405
- O CID, quando presente deve estar presente em [CidModel](https://github.com/GrupoBRA/Processos-Doc/wiki/CidModel) ou retonar status-code 412.
- Executar a simulação, gerar o relatório em arquivo temporário e retornar o resultado conforme o exemplo:


Body:
```Javascript
{
  "beneficio_id": "{snowflake-id}",
  "doc_type": "S|P",  //Simulação de aplicabilidade ou Proventos
  "pf_id": "{snowflake-id}",
  "servidor_id": "{snowflake-id}",
  "data_simulacao": "YYYY-MM-DD",
  "tipo": "aposentadoria|pensao"
  "cid": null,
  "incapacidade_em_atividade": "",
  "pensionistas": [
    {
      "idade": 10,
      "parentesco": "{hash}*",
      "pcd": false, // Pessoa com deficiência
    {
  ]
}
```

(*) [Hashes aqui](https://github.com/GrupoBRA/SocialAPI-v2-Doc/wiki/Composi%C3%A7%C3%A3o-familiar#hashes-de-meta-dados)

Validação do body:
   * O *doc-type* do tipo S não é aplicável a benefícios de classe(classe_beneficio) "I", "P" e "PT".
   * Para os benefícios de classe(classe_beneficio) "I" o campo *cid* é obrigatório.
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "relatorio_pdf": "{url_donwload}"
    }
  }
}
```
> 200 | 403 | 400 | 404 | 406 

## POST /v1/simulador/print/external-access/

Imprime os relatórios de simulação de uma determinada regra para um determinado servidor, utilizando o token de usuário social.

- Verificar se o pf_id e servidor_id informados são do usuário do token, senão retornar status-code 401
- A combinação pf_id + servidor_id deve ser válida e ambos devem estar vinculados a entidade do usuário ou retornar status-code 404.
- O beneficio_id informado deve ser válido e estar vinculado à entidade do usuário ou retornar status-code 405
- O CID, quando presente deve estar presente em [CidModel](https://github.com/GrupoBRA/Processos-Doc/wiki/CidModel) ou retonar status-code 412.
- Executar a simulação, gerar o relatório em arquivo temporário e retornar o resultado conforme o exemplo:


Body:
```Javascript
{
  "beneficio_id": "{snowflake-id}",
  "doc_type": "S|P",  //Simulação de aplicabilidade ou Proventos
  "pf_id": "{snowflake-id}",
  "servidor_id": "{snowflake-id}",
  "data_simulacao": "YYYY-MM-DD",
  "tipo": "aposentadoria|pensao"
  "cid": null,
  "incapacidade_em_atividade": "",
  "pensionistas": [
    {
      "idade": 10,
      "parentesco": "{hash}*",
      "pcd": false, // Pessoa com deficiência
    {
  ]
}
```

(*) [Hashes aqui](https://github.com/GrupoBRA/SocialAPI-v2-Doc/wiki/Composi%C3%A7%C3%A3o-familiar#hashes-de-meta-dados)

Validação do body:
   * O *doc-type* do tipo S não é aplicável a benefícios de classe(classe_beneficio) "I", "P" e "PT".
   * Para os benefícios de classe(classe_beneficio) "I" o campo *cid* é obrigatório.
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "relatorio_pdf": "{url_donwload}"
    }
  }
}
```
> 200 | 403 | 400 | 401 | 404 | 405 | 406 | 412

# Regra específica para um servidor

## POST /v1/simulador/{beneficio_id}/

Simula a possibilidade de um servidor abrir um processo de concessão de um determinado benefício

- Verificar se o usuário possui permissão para acessar este recurs, senão retornar status-code 401
- Executar a simulação e retornar o relatório conforme o exemplo:

Header:

> Authorizarion: Bearer {JWT}

> Content-Checksum: {SHA1-Payload}

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "resultado": false,
      "data_previsao": "2056-02-05",
      "extrato": {
        "idade": {
          "aplicavel": false,
          "requisito": 65,
          "relatorio": {
            "data_previsao": "2056-02-05",
            "anos": 28,
            "months": 11,
            "days": 26
          }
        },
        "tempo_contribuicao": {
          "aplicavel": true,
          "requisito": 25,
          "relatorio": {
            "data_previsao": "2012-07-09",
            "anos": 7,
            "meses": 6,
            "dias": 22,
            "excedente": true,
            "atual": {
              "anos": 31,
              "months": 6,
              "days": 17
            },
            "anterior": {
              "publico": {
                "total": 0,
                "anos": 0,
                "meses": 0,
                "dias": 0
              },
              "privado": {
                "total": 364,
                "anos": 0,
                "meses": 11,
                "dias": 29
              },
              "especial": {
                "total": 0,
                "anos": 0,
                "meses": 0,
                "dias": 0
              }
            }
          }
        },
        "tempo_servico_publico": {
          "aplicavel": true,
          "requisito": 10,
          "relatorio": {
            "data_previsao": "1998-07-12",
            "anos": 21,
            "meses": 6,
            "dias": 19,
            "excedente": true,
            "atual": {
              "anos": 31,
              "months": 6,
              "days": 17
            },
            "anterior": {
              "publico": {
                "total": 0,
                "anos": 0,
                "meses": 0,
                "dias": 0
              },
              "privado": {
                "total": 364,
                "anos": 0,
                "meses": 11,
                "dias": 29
              },
              "especial": {
                "total": 0,
                "anos": 0,
                "meses": 0,
                "dias": 0
              }
            }
          }
        },
        "tempo_cargo": {
          "aplicavel": true,
          "requisito": 5,
          "relatorio": {
            "data_previsao": "1993-07-13",
            "anos": 26,
            "meses": 6,
            "dias": 18,
            "excedente": true,
            "atual": {
              "anos": 31,
              "months": 6,
              "days": 17
            },
            "anterior": {
              "publico": {
                "total": 0,
                "anos": 0,
                "meses": 0,
                "dias": 0
              },
              "privado": {
                "total": 364,
                "anos": 0,
                "meses": 11,
                "dias": 29
              },
              "especial": {
                "total": 0,
                "anos": 0,
                "meses": 0,
                "dias": 0
              }
            }
          }
        }
      },
      "relatorio_pdf": ""
    }
  }
}
```
> 200 | 401 | 403 | 404

## Impressão das regras em massa

## POST /v1/simulador/print/all/

Imprime um relatório de simulação de uma ou mais regras para um determinado servidor.

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- A combinação pf_id + servidor_id deve ser válida e ambos devem estar vinculados a entidade do usuário ou retornar status-code 404.
- O beneficio_id informado deve ser válido e estar vinculado à entidade do usuário ou retornar status-code 405
- O CID, quando presente deve estar presente em [CidModel](https://github.com/GrupoBRA/Processos-Doc/wiki/CidModel) ou retornar status-code 412.
- Executar a simulação, gerar o relatório em arquivo temporário e retornar o resultado conforme o exemplo:


Body:
```Javascript
{
  "pf_id": "{snowflake-id}",
  "servidor_id": "{snowflake-id}",
  "data_simulacao": "YYYY-MM-DD",
  "cid": null,
  "incapacidade_em_atividade": "",
  "pensionistas": [
    {
      "idade": 10,
      "parentesco": "{hash}*",
      "pcd": false, // Pessoa com deficiência
    {
  ]
}
```

(*) [Hashes aqui](https://github.com/GrupoBRA/SocialAPI-v2-Doc/wiki/Composi%C3%A7%C3%A3o-familiar#hashes-de-meta-dados)

Validação do body:
   * O *doc-type* do tipo S não é aplicável a benefícios de classe(classe_beneficio) "I", "P" e "PT".
   * Para os benefícios de classe(classe_beneficio) "I" o campo *cid* é obrigatório.
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "relatorio_pdf": "{url_donwload}"
    }
  }
}
```
> 200 | 403 | 400 | 404 | 406 

## POST /v1/simulador/print/all/external-access/
Imprime um relatório de simulação de uma ou mais regras para um determinado servidor, utilizando o token de usuário social.
Alias [/v1/simulador/print/](https://github.com/GrupoBRA/Processos-Doc/wiki/Simula%C3%A7%C3%A3o#post-v1simuladorprintall)

Body:
```Javascript
{
  "pf_id": "{snowflake-id}",
  "servidor_id": "{snowflake-id}",
  "data_simulacao": "YYYY-MM-DD"
}
```

(*) [Hashes aqui](https://github.com/GrupoBRA/SocialAPI-v2-Doc/wiki/Composi%C3%A7%C3%A3o-familiar#hashes-de-meta-dados)

Validação do body:
   * O *doc-type* do tipo S não é aplicável a benefícios de classe(classe_beneficio) "I", "P" e "PT".
   * Para os benefícios de classe(classe_beneficio) "I" o campo *cid* é obrigatório.
Caso alguma dessas condições não sejam satisfeitas, retornar status code 406;

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "relatorio_pdf": "{url_donwload}"
    }
  }
}
```
> 200 | 403 | 400 | 404 | 406 
