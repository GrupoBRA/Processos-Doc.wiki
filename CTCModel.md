Collection para armazenar os dados das CTCs emitidas pela entidade ao conceder um processo ou de forma avulsa.

```Javascript
{
  "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
  "oeid": "3a95c3e244e390e7ca8ced6d3aXXXX",
  "pf_id": "{snowflake-id}",
  "servidor_id": "{snowflake-id}",
  "numero": "001/2020", //Automático
  "auth_key": "{6-byte-hex}",
  "history": [
    {
      "destinatario": "IPREV",
      "fonte_informacao": "SECRETARIA MUNICIPAL DE ADMINISTRAÇÃO",
      "depto_responsavel": "DEPARTAMENTO DE RECURSOS HUMANOS",
      "depto_nome_responsavel": "(CARIMBO E ASSINATURA)",
      "orgao_responsavel": "SECRETARIA DE ADMINISTRAÇÃO",
      "orgao_nome_responsavel": "(CARIMBO E ASSINATURA)",
      "ug_nome_responsavel": "ANTONIO CONSELHEIRO",
      "obs": "SEM VALOR LEGAL",
      "data_emissao_ctc": "2021-01-01",
      "numero_processo_adm": "000/2020",
      "url_pdf": "https://sa-east-1.amazonaws.com/",
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  ],
  "periodos": [
    {
      "pf_ctc_contr_hist_id": "{snowflake-id}",
      "inicio": "YYYY-MM-DD",
      "fim": "YYYY-MM-DD"
    }
  ],
  "periodos_deducao": [
    {
      "inicio": "YYYY-MM-DD",
      "fim": "YYYY-MM-DD",
      "tempo_dias": 10,
      "ocorrencia": "" // Faltas, Licenças, Licença sem vencimento, Suspensões, Disponibilidade, Outros
    }
  ],
  "periodos_deducao_justificativa": [
    {
      "inicio": "YYYY-MM-DD",
      "fim": "YYYY-MM-DD",
      "tempo_dias": 10,
      "ocorrencia": ""
    }
  ],
  "periodos_especiais": [
    {
      "inicio": "YYYY-MM-DD",
      "fim": "YYYY-MM-DD",
      "tipo": "PCD_GRAVE" //PCD_GRAVE = Deficiencia Grave, PCD_MODERADA = Deficiencia Moderada, PCD_LEVE = Deficiencia Leve, PER = Periculosidade, INS = Insalubridade.
    }
  ],
  "uupfid": "66eda041f016cc30f4987170ff0f9d",
  "data_hora": "2018-03-30T00:00:00.000Z",
  "status": [
    {
      "active": true,
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  ]
}
```