Collection para armazenar configurações diversas referentes aos processos de concessão em cada entidade.
```Javascript
{
  "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
  "oeid": "3a95c3e244e390e7ca8ced6d3aXXXX",
  "uupfid": "66eda041f016cc30f4987170ff0f9d",
  "data_hora": "2018-03-30T00:00:00.000Z",
  "params": [
    {
      "idade_limite_pensao": 21,  // Idade limite para pensão provisória(filhos/enteados/netos)
      "compulsoria_flexivel": true, // Permitir melhor regra ou somente compulsória aos 75 anos
      "ingresso_servico_flexivel": true, // Permitir considerar ingressos em períodos anteriores públicos como data de ingresso no serviço público ou não
      "pensao_rateio_percentual": { //100 para ambos: o valor do benefício será divido em partes iguais para todos independente do parentesco
        "conjuge_companheiro": 50.00,
        "filhos": 50.00,
      },
      "entidade_aderente_pensao_13135": false,
      "legalidade_redutor_proventos_ultima_remuneracao": "",
      "teto_remuneracao_esfera_rpps": 39200.0,
      "ctc_lei": "3023/2000",
      "ctc_data_lei": "2000-12-28",
      "ctc_orgao_destinatario": "IPREV",
      "ctc_fonte_informacao": "SECRETARIA DE ADMINISTRAÇÃO",
      "ctc_url_homologacao": "https://iprev.maragogi.al.gov.br",
      "ctc_depto_responsavel": "DEPARTAMENTO DE RECURSOS HUMANOS",
      "ctc_depto_nome_responsavel": "(CARIMBO E ASSINATURA)",
      "ctc_orgao_responsavel": "SECRETARIA DE ADMINISTRAÇÃO",
      "ctc_orgao_nome_responsavel": "(CARIMBO E ASSINATURA)",
      "ctc_ug_nome_responsavel": "ANTONIO CONSELHEIRO",      
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z",
    }
  ]
}
```