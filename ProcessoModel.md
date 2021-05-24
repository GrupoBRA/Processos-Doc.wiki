Collection a ser utilizada para armazenar todos os dados acerca de um processo e a sua tramitação.

```Javascript
{
  "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
  "oeid": "3a95c3e244e390e7ca8ced6d3aXXXX",
  "uupfid": "66eda041f016cc30f4987170ff0f9d",
  "data_hora": "2018-03-30T00:00:00.000Z",
  "tipo_processo": "aposentadoria/pensao",
  "beneficio_id": "{snowflake_id}",
  "interessado": {
    "pf_id": "{snowflake_id}",
    "servidor_id": "{snowflake_id}",
    "requerente": "{pf_id}",
    "pensionistas": [
       {pf_id},
       {pf_id}
       // (...)
    ]
  },
  "meta_processo": [
    {
      "numero": "930/2020",
      "data_processo": "2020-01-01",
      "numero_portaria": "001",
      "data_portaria": "2020-15-01",
      "numero_oficio": "001",
      "data_oficio": "2020-15-01",
      "data_concessao": "2020-31-01",
      "uupfid": "{snowflake_id}",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  ],
  "meta_beneficio_processo": [
    {
      "incapacidade_em_atividade": false,
      "cid_incapacidade": "B260",
      "uupfid": "{snowflake_id}",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  ],
  "status": [
    {
      "id": "ABERTO|DEFERIDO|ENVIADO_TCE|INDEFERIDO_TCE|IMPROCEDENTE_TCE|HOMOLOGADO_TCE|DESATIVADO",
      "uupfid": "{snowflake_id}",
      "daa_hora": "2020-01-01 00:00:00"
    }
  ],
  "documentos": [
    {
      "id": "{snowflake_id}",
      "titulo": "Declaração de acordo e ciência",
      "tipo": "auto|input",  //auto: Gerado pelo sistema com base em templates. input: Criado através de input do usuário
      "obrigatorio": true,
      "ordem": 0,
      "status": [
        {
          "active": true,
          "uupfid": "{snowflake_id}",
          "data_hora": "2020-01-01 00:00:00"
        }
      ]
    }
  ],
  "arquivos": [
    {
      "id": "{snowflake_id}",
      "ordem": 1,
      "nome": "copia_do_RG_frente_verso.jpg",
      "uupfid": "{snowflake_id}",
      "data_hora": "2020-01-01 00:00:00",
      "status": [
        {
          "active": true,
          "uupfid": "{snowflake_id}",
          "data_hora": "2020-01-01 00:00:00"
        }
      ]
    }
  ]
}
```