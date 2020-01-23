### Prototype - Base model para todas as regras
```Javascript
{
  "regra": "Aposentadoria Voluntária por Idade - Geral (Regra Transição 1 ingresso até a aprovação da Lei)",
  "requirements": [
    {
      "idade": {
        "h": 0,
        "m": 0,
        "progressao": {
          "h": 0,
          "m": 0,
          "fator": 0
        }
      },
      "contribuicao": {
        "h": 0,
        "m": 0,
        "progressao": {
          "h": 0,
          "m": 0,
          "fator": 0
        }
      },
      "servico_publico": {
        "h": 0,
        "m": 0,
        "progressao": {
          "h": 0,
          "m": 0,
          "fator": 0
        }
      },
      "cargo": {
        "h": 0,
        "m": 0,
        "progressao": {
          "h": 0,
          "m": 0,
          "fator": 0
        }
      },
      "transicao_data": {
        "parametro_data": null,
        "valores": {
          "h": null,
          "m": null
        }
      },
      "redutor_professor": {
        "parametro": null,
        "valores": {
          "h": 0,
          "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      },
      "tempo_condicao": {
        "parametro": null,
        "valores": {
          "h": 0,
          "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      },
      "pontuacao": {
        "parametros": [
        ],
        "valores": {
          "h": 0,
          "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      }
    }
  ]
}
```

### Aposentadoria Compulsória
```Javascript
{
  "regra": "Aposentadoria Compulsória",
  "requirements": [
    {
      "idade": {
        "h": 75,
        "m": 75,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "contribuicao": {
        "h": 0,
        "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "servico_publico": {
        "h": 0,
        "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "cargo": {
        "h": 0,
        "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "redutor_professor": {
        "parametro": null,
        "valores": {
          "h": 0,
          "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      },
      "tempo_condicao": {
        "parametro": null,
        "valores": {
          "h": 0,
          "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      }
    }
  ]
}
```

### Aposentadoria por Idade(Normal e Professor): 
```
{
  "regra": "Aposentadoria por Idade",
  "requirements": [
    {
      "idade": {
        "h": 65,
        "m": 62,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "contribuicao": {
        "h": 25,
        "m": 25,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "servico_publico": {
        "h": 10,
        "m": 10
      },
      "cargo": {
        "h": 5,
        "m": 5,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "redutor_professor": {
        "parametro": "IDADE",
        "valores": {
          "h": 5,
          "m": 5,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      },
      "tempo_condicao": {
        "parametro": null,
        "valores": {
          "h": 0,
          "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      }
    }
  ]
}
```

### Aposentadoria por Idade - Atividade exposta a agentes nocivos
```Javascript
{
  "regra": "Aposentadoria por Idade - Atividade exposta a agentes nocivos",
  "requirements": [
    {
      "idade": {
        "h": 60,
        "m": 60
      },
      "contribuicao": {
        "h": 25,
        "m": 25,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "servico_publico": {
        "h": 10,
        "m": 10
      },
      "cargo": {
        "h": 5,
        "m": 5
      },
      "redutor_professor": {
        "parametro": null,
        "valores": {
          "h": 0,
          "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      },
      "tempo_condicao": {
        "parametro": "EXPOSICAO_AGENTES_NOCIVOS",
        "valores": {
          "h": 25,
          "m": 25,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      }
    }
  ]
}
```

### Aposentadoria por Idade - PCD
```Javascript
{
  "regra": "Aposentadoria por Idade - PCD",
  "requirements": [
    {
      "idade": {
        "h": 0,
        "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "contribuicao": {
        "h": 25,
        "m": 20,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "servico_publico": {
        "h": 0,
        "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "cargo": {
        "h": 0,
        "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "redutor_professor": {
        "parametro": null,
        "valores": {
          "h": 0,
          "m": 0
        }
      },
      "tempo_condicao": {
        "parametro": "PCD_GRAVE",
        "valores": {
          "h": 1,
          "m": 1,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      }
    },
    {
      "idade": {
        "h": 0,
        "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "contribuicao": {
        "h": 29,
        "m": 24
      },
      "servico_publico": {
        "h": 0,
        "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "cargo": {
        "h": 0,
        "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "redutor_professor": {
        "parametro": null,
        "valores": {
          "h": 0,
          "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      },
      "tempo_condicao": {
        "parametro": "PCD_MODERADA",
        "valores": {
          "h": 1,
          "m": 1,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      }
    },
    {
      "idade": {
        "h": 0,
        "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "contribuicao": {
        "h": 33,
        "m": 28,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "servico_publico": {
        "h": 0,
        "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "cargo": {
        "h": 0,
        "m": 0
      },
      "redutor_professor": {
        "parametro": null,
        "valores": {
          "h": 0,
          "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      },
      "tempo_condicao": {
        "parametro": "PCD_LEVE",
        "valores": {
          "h": 1,
          "m": 1,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      }
    },
    {
      "idade": {
        "h": 60,
        "m": 55,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "contribuicao": {
        "h": 0,
        "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "servico_publico": {
        "h": 0,
        "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "cargo": {
        "h": 0,
        "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
      },
      "redutor_professor": {
        "parametro": null,
        "valores": {
          "h": 0,
          "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      },
      "tempo_condicao": {
        "parametro": "PCD_TODAS",
        "valores": {
          "h": 15,
          "m": 15,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      }
    }
  ]
}
```

### Aposentadoria Voluntária por Idade - Geral (Regra Transição 1 ingresso até a aprovação da Lei)
```Javascript
{
  "regra": "Aposentadoria Voluntária por Idade - Geral (Regra Transição 1 ingresso até a aprovação da Lei)",
  "requirements": [
    {
      "idade": {
        "h": 61,
        "m": 56,
        "progressao": {
          "h": 0,
          "m": 0,
          "fator": 0
        }
      },
      "contribuicao": {
        "h": 35,
        "m": 30,
        "progressao": {
          "h": 0,
          "m": 0,
          "fator": 0
        }
      },
      "servico_publico": {
        "h": 20,
        "m": 20,
        "progressao": {
          "h": 0,
          "m": 0,
          "fator": 0
        }
      },
      "cargo": {
        "h": 5,
        "m": 5,
        "progressao": {
          "h": 0,
          "m": 0,
          "fator": 0
        }
      },
      "transicao": {
        "parametro": "DATA_ADMISSAO",
        "valores": {
          "h": "$_DATA_LEI",
          "m": "$_DATA_LEI"
        }
      },
      "redutor_professor": {
        "parametro": null,
        "valores": {
          "h": 0,
          "m": 0,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      },
      "tempo_condicao": {
        "parametro": null,
        "valores": {
          "h": 1,
          "m": 1,
          "progressao": {
            "h": 0,
            "m": 0,
            "fator": 0
          }
        }
      },
      "pontuacao": {
        "parametros": [
          "IDADE",
          "TEMPO_CONTRIBUICAO"
        ],
        "valores": {
          "h": 96,
          "m": 86,
          "progressao": {
            "h": 105,
            "m": 100,
            "fator": 1
          }
        }
      }
    }
  ]
}
```