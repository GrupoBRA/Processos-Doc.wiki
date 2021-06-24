Collection utilizada para armazenar o fluxo de processos(workflow) parametrizável de uma entidade
```Javascript
{
  "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
  "oeid": "3a95c3e244e390e7ca8ced6d3aXXXX",
  "uupfid": "66eda041f016cc30f4987170ff0f9d",
  "data_hora": "2018-03-30T00:00:00.000Z",
  "workflow": [
    {
      "status_id": "{3-bytes-hex}",
      "templates": [
        "{snowflake-id}",
        "{snowflake-id}"
      ],
      "uupfid": "{snowflake_id}",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  ],
  "status": [
    {
      "active": true,
      "uupfid": "{snow-flake-id}",
      "data_hora": "{%Y-%m-%d %H:%M:%S}"
    }
  ]
}
```
