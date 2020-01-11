```Javascript
{
  "_id": "bd3260ab4e7baabb125e39409ec1f1",
  "regras": [
    // Regra 0: 100 % da média
    [
      {
        "media": 100
      }
    ],
    // regra 1: 60 % da média + (bonus por ano além dos 20 aos 25 anos idade/contribuição) + (10% de bonus aos 26 anos de idade/contribuição) sobre a média ou salário minimo
    [
      {
        "media": 60
      },
      {
        "bonus": {
          "tipo": "contribuicao|idade",
          "base": "média/sal. minimo",
          "min": 20,
          "max": 25,
          "step": 1,
          "bonus": 2
        }
      },
      {
        "faixas": [
          {
            "idade": 26,
            "bonus": 10
          }
        ]
      }
    ]
  ]
}
```