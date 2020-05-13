Collection onde será feito o controle dos próximos números disponíveis para processo, portaria e oficio.

```Javascript
{
  "_id": "3a95c3e244e390e7ca8ced6d3abc0b_3a95c3e244e390e7ca8ced6d3aXXXX_processo_2020", // oid_oeid_tipo_ano
  "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
  "oeid": "3a95c3e244e390e7ca8ced6d3aXXXX",
  "tipo": "processo", // processo, portaria ou oficio
  "next_number": 5,
  "numbers_used": [1, 4],
  "numbers_not_used": [
    {
      "number": 2,
      "data_hora": "%Y-%m-%d %H:%M:%S"
    },
    {
      "mes": 3,
      "data_hora": "%Y-%m-%d %H:%M:%S"
    }
  ]
}
```