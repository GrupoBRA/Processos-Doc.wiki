### Aposentadoria Compulsória
```Javascript
{
  "regra": "Aposentadoria Compulsória",
  "requirements": [
    {
      "default": true,
      "idade": {
        "h": 75,
        "m": 75
      },
      "contribuicao": {
        "h": 0,
        "m": 0
      },
      "servico_publico": {
        "h": 0,
        "m": 0
      },
      "cargo": {
        "h": 0,
        "m": 0
      },
      "redutor_professor": {
        "parametro": null,
        "valores": {
          "h": 0,
          "m": 0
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
      "default": true,
      "idade": {
        "h": 65,
        "m": 62
      },
      "contribuicao": {
        "h": 25,
        "m": 25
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
        "parametro": "IDADE",
        "valores": {
          "h": 5,
          "m": 5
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
      "default": true,
      "idade": {
        "h": 60,
        "m": 60
      },
      "contribuicao": {
        "h": 25,
        "m": 25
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
          "m": 0
        }
      },
      "tempo_condicao": {
        "parametro": "EXPOSICAO_AGENTES_NOCIVOS",
        "valores": {
          "h": 25,
          "m": 25
        }
      }
    }
  ]
}
```