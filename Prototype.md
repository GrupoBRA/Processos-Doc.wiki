```Javascript
//Normal/Professor. Geral/Transição

// Aposentadoria por incapacidade
calculo1 = {
  "_id": "bd3260ab4e7baabb125e39409ec1f1",
  "name": "Incapacidade. Incapacidade decorrente de atividade",
  "calculos": [
    {
      "constraints": [
        {
          "default": true
        }
      ],
      "steps": [
        [
          {
            "tipo": "media",
            "media": 60
          },
          {
            "tipo": "bonus",
            "bonus": {
              "tipo": "contribuicao",
              "min": 20,
              "max": null,
              "bonus": 2,
              "step": 1
            }
          }
        ]
      ]
    },
    {
      "constraints": [
        {
          "default": false,
          "input": {
            'em_atividade': true  //Incapacidade adquirida em decorrência da ativade(Parâmetro do processo individual)
          }
        }
      ],
      "steps": [
        [
          {
            "tipo": "media",
            "media": 100
          }
        ]
      ]
    }
  ]
}

// Compulsória, Idade((Geral) Normal/professor/PNE(Geral)/Nocivos)
calculo2 = {
  "_id": "bd3260ab4e7baabb125e39409ec1f1",
  "name": "Compulsória, Idade(Geral), Idade(Normal/Professor), Idade(PNE(Geral)), Idade(Nocivos)",
  "calculos": [
    {
      "constraints": [
        {
          "default": true
        }
      ],
      "steps": [
        [
          {
            "tipo": "media",
            "media": 60
          },
          {
            "tipo": "bonus",
            "bonus": {
              "tipo": "contribuicao",
              "min": 20,
              "max": null,
              "bonus": 2,
              "step": 1
            }
          }
        ]
      ]
    }
  ]
}


// Aposentadoria por Idade(Transição 1 e 2) Normal/Professor/PNE(Transição)
calculo3 = {
  "_id": "bd3260ab4e7baabb125e39409ec1f1",
  "name": "Idade(Transição 1 Normal), Idade(Transição 1 Professor), Idade(Transição 2 Normal), Idade(Transição 2 Professor) e Idade(Transição PNE)",
  "calculos": [
    {
      "constraints": [
        {
          "default": true
        }
      ],
      "steps": [
        [
          {
            "tipo": "media",
            "media": 60
          },
          {
            "tipo": "bonus",
            "bonus": {
              "tipo": "contribuicao",
              "min": 20,
              "max": null,
              "bonus": 2,
              "step": 1
            }
          }
        ]
      ]
    },
    {
      "constraints": [
        {
          "default": false,
          "input": {
            'ingresso': "2003-12-31"  //Data máxima para ingresso no serviço público
          },
          "idade_m": 62,
          "idade_h": 65
        }
      ],
      "steps": [
        [
          {
            "tipo": "paridade",
            "media": null
          }
        ]
      ]
    }
  ]
}

// Aposentadoria por idade(Agentes nocivos). Transição
calculo4 = {
  "_id": "bd3260ab4e7baabb125e39409ec1f1",
  "name": "Idade(Nocivos) Transição",
  "calculos": [
    {
      "constraints": [
        {
          "default": true
        }
      ],
      "steps": [
        [
          {
            "media": 60
          },
          {
            "bonus": {
              "tipo": "contribuicao",
              "min": 25,
              "max": null,
              "bonus": 2,
              "step": 1
            }
          }
        ]
      ]
    }
  ]
}
