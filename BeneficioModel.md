Collection utilizada para armazenar as meta-informações como regras de aplicabilidade, cálculo, texto legal, documentos automatizados para o processo etc, acerca dos benefícios a serem concedidos.

```Javascript
{
  "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
  "oeid": "3a95c3e244e390e7ca8ced6d3aXXXX",
  "uupfid": "66eda041f016cc30f4987170ff0f9d",
  "data_hora": "2018-03-30T00:00:00.000Z",
  "tipo_beneficio": "aposentadoria/pensao",
  "nome_beneficio": "Aposentadoria por Idade",
  "documentos_default": [
    {
      "titulo": "requerimento de documentação funcional",
      "template_id": "{snowflake_id}",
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
```