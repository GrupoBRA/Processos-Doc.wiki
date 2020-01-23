### Aposentadoria Compulsória
```Javascript
{
  "regra": "Aposentadoria Compulsória",
  "requirements": [
    {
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
        "parametro": "idade",
        "valores": {
          "h": 5,
          "m": 5
        }
      }
    }
  ]
}
```