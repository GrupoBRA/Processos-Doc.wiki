# Todas as regras para um servidor

# POST /v1/simulador/
Simula todas as regras para um determinado servidor

- Verificar se o usuário possui permissão para acessar este recurs, senão retornar status-code 401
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
        "texto_legal": "",
        "classe_beneficio": "Art. 40, § 1º, inciso II da Constituição Federal, de 05/10/1988",
        "simulacao": {
          "resultado": false,
          "data_previsao": "2056-02-05",  //Null quando inelegível
          "data_transicao": "2003-12-31",
          "exclusiva_magisterio": false,
          "invalidez": false,
          "proventos": "I|P|V"  //Integrais|Proporcionais|Variáveis
        }
      }
    ]
  }
}
```
> 200 | 403 | 400 | 406 

# Regra específica para um servidor


### POST /v1/simulador/{beneficio_id}/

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