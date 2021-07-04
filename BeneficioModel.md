Collection utilizada para armazenar as meta-informações como regras de aplicabilidade, cálculo, texto legal, documentos automatizados para o processo etc, acerca dos benefícios a serem concedidos.

```Javascript
{
  "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
  "oeid": "3a95c3e244e390e7ca8ced6d3aXXXX",
  "uupfid": "66eda041f016cc30f4987170ff0f9d",
  "data_hora": "2018-03-30T00:00:00.000Z",
  "tipo_beneficio": "aposentadoria/pensao",
  "beneficio_meta":[
    {
      "nome_beneficio": "Aposentadoria por Idade",
      "texto_legal": "Constituição Federal - Art 40.",
      "classe_beneficio": "C, T, R, PP, I, P, PT", //Compulsória, Transição, Regular, Professor, Invalidez/Incapacidade, Pensão Vitalícia, Pensão Temporária
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  ],
  "documentos_auto": [
    {
      "titulo": "requerimento de documentação funcional",
      "template_id": "{snowflake_id}",
      "obrigatorio": true,
      "uupfid": "{snowflake_id}",
      "data_hora": "2018-03-30T00:00:00.000Z",
      "status": [
        {
          "active": true,
          "uupfid": "{snowflake_id}",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      ]
    }
  ],
  "regras_elegibilidade": {
    "regra": "Aposentadoria por Idade",
    "data_lei": "2020-02-05",
    "requirements": [ // terá apenas uma posição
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
      "requerimentos": {
        "default": true
      },
      "passos": [
        {
          "tipo": "media",
          "media": 60,
          "proporcionalidade": 0,
          "invalidez": false,
          "redutor_art2_ec41": false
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
        }
      ]
    }
  ],
  "status": [
    {
      "active": true,
      "uupfid": "{snowflake_id}",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  ]
}
```
Descrição da seção bonus: Bônus de ***2***% ao ano para cada ***1*** ano que ultrapassar os ***20*** anos de ***contribuição***, até o limite de ***infinito***.