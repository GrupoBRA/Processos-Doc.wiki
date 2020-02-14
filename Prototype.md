```Javascript
//Normal/Professor. Geral/Transição

// Aposentadoria por incapacidade
calculo1 = {
  "calculos": [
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
            "parametro": "contribuicao",
            "min": 21,
            "max": null,
            "bonus": 2,
            "unidade": 1
          }
        }
      ]
    },
    {
      "descricao": "100% da média",
      "tipo": "media",
      "requerimentos": {
        "default": false,
        "parametro": {
          "nome": "INCAPACITADO_EM_ATIVIDADE",
          "valor": 'true'
        }
      },
      "passos": [
        {
          "tipo": "media",
          "media": 100
        }
      ]
    }
  ]
}

// Compulsória, Idade((Geral) Normal/professor/PNE(Geral)/Nocivos)
calculo2 = {
  "calculos": [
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
            "parametro": "contribuicao",
            "min": 21,
            "max": null,
            "bonus": 2,
            "unidade": 1
          }
        }
      ]
    }
  ]
}


// Aposentadoria por Idade(Transição 1 e 2) Normal/Professor/PNE(Transição)
calculo3 = {
  "calculos": [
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
            "parametro": "contribuicao",
            "min": 21,
            "max": null,
            "bonus": 2,
            "unidade": 1
          }
        }
      ]
    },
    {
      "descricao": "Paridade",
      "tipo": "paridade",
      "requerimentos": {
        "default": false,
        "transicao_data": {
          "parametro_data": "DATA_ADMISSAO",
          "valores": {
            "h": "2003-12-31",
            "m": "2003-12-31"
          }
        },
        "idade": {
          "h": 65,
          "m": 62
        }
      },
      "passos": [
        {
          "tipo": "paridade"
        }
      ]
    }
  ]
}

// Aposentadoria por idade(Agentes nocivos). Transição
calculo4 = {
  "calculos": [
    {
      "descricao": "60% da méia + 2% ao ano > 25 anos de contribuição",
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
            "parametro": "contribuicao",
            "min": 26,
            "max": null,
            "bonus": 2,
            "unidade": 1
          }
        }
      ]
    }
  ]
}