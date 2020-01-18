Collection a ser utilizada para armazenar os status de processo de forma configurável por entidade.

```Javascript
{
  "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
  "oeid": "3a95c3e244e390e7ca8ced6d3aXXXX",
  "status": [
    {
      "name": "DESATIVADO",  // Status do sistema, todas as entidades devem possuí-lo por padrão
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    },
    {
      "name": "ABERTO", // Status do sistema, todas as entidades devem possuí-lo por padrão
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    },
    {
      "name": "DEFERIDO",
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    },
    {
      "name": "ENVIADO_TCE",
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    },
    {
      "name": "INDEFERIDO_TCE",
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    },
    {
      "name": "IMPROCEDENTE_TCE",
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    },
    {
      "name": "HOMOLOGADO_TCE",
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  ]
}
```