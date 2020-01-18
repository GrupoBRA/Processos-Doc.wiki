Collection utilizada para armazenar os dados da entidade, como suas configurações especificas, permissões de usuário, tabelas de salário minínimo e outras informações que podem ser únicas de cada órgão.
```Javascript
{
  "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
  "oeid": "3a95c3e244e390e7ca8ced6d3aXXXX",
  "uupfid": "66eda041f016cc30f4987170ff0f9d",
  "data_hora": "2018-03-30T00:00:00.000Z",
  "admin": [
    {
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "created": {
        "uupfid": "66eda041f016cc30f4987170ff0f9d",
        "data_hora": "2018-03-30T00:00:00.000Z"
      },
      "status": [
        {
          "active": true,
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      ]
    }
  ],
  "access": [
    {
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "created": {
        "uupfid": "66eda041f016cc30f4987170ff0f9d",
        "data_hora": "2018-03-30T00:00:00.000Z"
      },
      "sections": [
        {
          "id": "competencia",
          "access_level": [
            {
              "value": "read|write",
              "uupfid": "66eda041f016cc30f4987170ff0f9d",
              "data_hora": "2018-03-30T00:00:00.000Z"
            }
          ],
          "status": [
            {
              "active": true,
              "uupfid": "66eda041f016cc30f4987170ff0f9d",
              "data_hora": "2018-03-30T00:00:00.000Z"
            }
          ]
        }
      ],
      "status": [
        {
          "active": true,
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      ]
    }
  ],
  "logomarca": [
    {
      "file_id": "01aba96c158400adf71a72b5c9c705.jpg",
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  ],
  "gestores": [
    {
      "pf_id": "bd3260ab4e7baabb125e39409ec1f1",
      "cargo": "Diretor(a) Presidente",
      "active": true,
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  ],
  "legislacao": [
    {
      "lei": "EC 41/2003",
      "publicacao": "2003-12-31",
      "vigencia": "2004-01-01",
      "active": true,
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  ],
  "status": [
    {
      "id": "{3-bytes-hex}"
      "name": "DESATIVADO",  // Status do sistema, todas as entidades devem possuí-lo por padrão
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    },
    {
      "id": "{3-bytes-hex}"
      "name": "ABERTO", // Status do sistema, todas as entidades devem possuí-lo por padrão
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    },
    {
      "id": "{3-bytes-hex}"
      "name": "DEFERIDO",
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    },
    {
      "id": "{3-bytes-hex}"
      "name": "ENVIADO_TCE",
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    },
    {
      "id": "{3-bytes-hex}"
      "name": "INDEFERIDO_TCE",
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    },
    {
      "id": "{3-bytes-hex}"
      "name": "IMPROCEDENTE_TCE",
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    },
    {
      "id": "{3-bytes-hex}"
      "name": "HOMOLOGADO_TCE",
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  ]
}

```