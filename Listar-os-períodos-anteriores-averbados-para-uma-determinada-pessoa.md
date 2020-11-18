
1. Enviar uma requisição para o [este end-point](https://github.com/GrupoBRA/SocialAPI-v2-Doc/wiki/Exchange), passando o seguinte payload:

```Javascipt
{
  "pf_ids": [
    "{pf_id}"
  ],
  "options": [
    "nome",
    "cpf",
    {
      "documentos": [
        "ctc"
      ]
    }
  ]
}
```

Exemplo de resposta:

```Javascript
{
  "success": true,
  "data": {
    "SocialAPI": [
      {
        "pf_id": "4779055933087302809",
        "nome": "FELIPHE AUGUSTO BUENO",
        "cpf": "02401627146",
        "pf_cpf_valid": true,
        "documentos": {
          "ctc": [
            {
              "ctc_num": "1004/2019",
              "ctc_emissor": "RGPS",
              "ctc_cnpj_emissor": "09022900000104",
              "ctc_emissao": "2019-01-15",
              "periodos": [
                {
                  "pf_ctc_contr_hist_id": "5304877792524333971",
                  "ctc_contr_nulo": "N",
                  "pf_ctc_contr_nulo_motivo": null,
                  "pf_ctc_contr_empregador": null,
                  "ctc_contr_inicio": "2015-01-01",
                  "ctc_contr_term": "2015-12-31",
                  "ctc_contr_dias_desc": 365,
                  "ctc_contr_dias_liq": null,
                  "ctc_contr_iniciativa": "V",
                  "ctc_contr_cargo_esp": 0,
                  "ctc_contr_cargo": "ADMINISTRADOR",
                  "ctc_contr_regime": "RGPS",
                  "ctc_contr_cnpj": "09022900000104"
                }
              ]
            }
          ]
        }
      }
    ]
  }
}
```
Status code:
> 200
