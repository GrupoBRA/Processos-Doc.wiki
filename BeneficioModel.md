Collection utilizada para armazenar as meta-informações como regras de aplicabilidade, cálculo, texto legal, documentos automatizados para o processo etc, acerca dos benefícios a serem concedidos.

```Javascript
{
  "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
  "oeid": "3a95c3e244e390e7ca8ced6d3aXXXX",
  "uupfid": "66eda041f016cc30f4987170ff0f9d",
  "data_hora": "2018-03-30T00:00:00.000Z",
  "tipo_beneficio": "aposentadoria/pensao",
  "nome_beneficio": "Aposentadoria por Idade",
  "texto_legal": "Constituição Federal - Art 40.",
  "classe_beneficio": "C, T, R, P, PT", //Compulsória, Transição ou Regular, Pensão Vitalícia, Pensão Temporária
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
  "regras_elegibilidade": [], // Em análise
  "regras_calculo": [
    {
      "requerimentos": [
        {
          "default": true
        }
      ],
      "passos": [
        [
          {
            "tipo": "media",
            "media": 60
          },
          {
            "tipo": "bonus", // Vide descrição abaixo
            "bonus": {
              "parametro": "contribuicao", // Parâmetro temporal, que será utilizado para calcular o bônus do servidor: idade ou tempo de contribuição
              "min": 21, // Valor minimo do parametro que o servidor deve poussuir para aplicação do bônus
              "max": null, // Valor máximo do parametro para multiplicação
              "bonus": 2, // Porcentagem a ser multiplicada pela unidade de multiplicação
              "unidade": 1  // Unidade de multiplição
            }
          }
        ]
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