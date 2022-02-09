### POST /v1/ctc/
Cria um novo modelo de ctc

 - Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
 - Verificar se já existe um documento de ctc para o pf_id e servidor_id informado, caso exista, retornar status-code 409
 - Inserir o documento conforme o modelo [ctc_model](https://github.com/GrupoBRA/Processos-Doc/wiki/CTCModel)
 - Retornar conforme o exemplo
 - Quando os parametros da entidade não são informados, é assumido os parametros já cadastrados para a entidade

Header:
> Authorization: Bearer {JWT}

Body:
```Javascript
{
  "pf_id": "{snow-flake-id}",
  "servidor_id": "{snow-flake-id}",
  "destinatario": "IPREV", // ou null
  "fonte_informacao": "SECRETARIA MUNICIPAL DE ADMINISTRAÇÃO", // ou null
  "depto_responsavel": "DEPARTAMENTO DE RECURSOS HUMANOS", // ou null
  "depto_nome_responsavel": "(CARIMBO E ASSINATURA)", // ou null
  "orgao_responsavel": "SECRETARIA DE ADMINISTRAÇÃO", // ou null
  "orgao_nome_responsavel": "(CARIMBO E ASSINATURA)", // ou null
  "ug_nome_responsavel": "ANTONIO CONSELHEIRO", // ou null
  "obs": "SEM VALOR LEGAL", // ou null
  "data_emissao_ctc": "2021-01-01", // ou null(utilizar data atual neste caso)
  "versao_ctc": "R|RV", // Reemissão|Revisão ou null
  "numero_processo_adm": "000/2020", // ou null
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
  "periodos_compreendidos": [
    {
      "inicio": "YYYY-MM-DD",
      "fim": "YYYY-MM-DD" 
    }
  ]
}
```
Response:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "ctc_id": "{snow-flake-id}"
    }
  }
}
```
Status-codes:
> 201 | 400 | 401 | 403 | 406 | 409

### PUT /v1/ctc/{ctc_id}/
Altera o modelo de ctc informado no parametro

 - Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
 - Verificar se existe um documento de ctc para o ctc_id informado, se não retornar status-code 404
 - Alterar o documento de acordo com o payload
Header:
> Authorization: Bearer {JWT}

Body:
```Javascript
{
  "destinatario": "IPREV",
  "fonte_informacao": "SECRETARIA MUNICIPAL DE ADMINISTRAÇÃO",
  "depto_responsavel": "DEPARTAMENTO DE RECURSOS HUMANOS",
  "depto_nome_responsavel": "(CARIMBO E ASSINATURA)",
  "orgao_responsavel": "SECRETARIA DE ADMINISTRAÇÃO",
  "orgao_nome_responsavel": "(CARIMBO E ASSINATURA)",
  "ug_nome_responsavel": "ANTONIO CONSELHEIRO",
  "obs": "SEM VALOR LEGAL",
  "data_emissao_ctc": "2021-01-01", // ou null
  "versao_ctc": "R|RV", // Reemissão|Revisão ou null
  "numero_processo_adm": "000/2020", // ou null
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
      "tipo": "PCD_GRAVE"
    }
  ],
  "periodos_compreendidos": [
    {
      "inicio": "YYYY-MM-DD",
      "fim": "YYYY-MM-DD" 
    }
  ]
}
```
Status-codes:
> 200 | 400 | 401 | 403 | 404 | 406 

### GET /v1/ctc/{ctc_id}/
Retorna as informações da ctc

 - Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
 - Verificar se já existe um documento de ctc para o ctc_id informado e se o mesmo está ativo, caso não exista, retornar status-code 404
 - Retornar conforme o exemplo

Header:
> Authorization: Bearer {JWT}

Body:
{empty}

Response:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "ctc_id": "{snow-flake-id}",
      "pf_id": "{snow-flake-id}",
      "servidor_id": "{snow-flake-id}",
      "numero": "001/2020",
      "auth_key": "{6-byte-hex}",
      "destinatario": "IPREV",
      "fonte_informacao": "SECRETARIA MUNICIPAL DE ADMINISTRAÇÃO",
      "depto_responsavel": "DEPARTAMENTO DE RECURSOS HUMANOS",
      "depto_nome_responsavel": "(CARIMBO E ASSINATURA)",
      "orgao_responsavel": "SECRETARIA DE ADMINISTRAÇÃO",
      "orgao_nome_responsavel": "(CARIMBO E ASSINATURA)",
      "ug_nome_responsavel": "ANTONIO CONSELHEIRO",
      "obs": "SEM VALOR LEGAL",
      "data_emissao_ctc": "2021-01-01", // ou null
      "versao_ctc": "R|RV", // Reemissão|Revisão ou null
      "numero_processo_adm": "000/2020",
      "url_pdf": "https://sa-east-1.amazonaws.com/",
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
          "ocorrencia": ""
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
          "tipo": "PCD_GRAVE"
        }
      ],
      "periodos_compreendidos": [
        {
          "inicio": "YYYY-MM-DD",
          "fim": "YYYY-MM-DD" 
        }
      ],
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  }
}
```
Status-codes:
> 200 |  401 | 403 | 404

### HEAD /v1/ctc/{ctc_id}/
Reprocessa uma CTC de acordo com a ctc_id informada na URL

 - Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
 - Verificar se existe um documento de ctc para o ctc_id informado, se não retornar status-code 404
 - Reprocessar a CTC localizada e atualizar a url do arquivo PDF associado à esta
Header:
> Authorization: Bearer {JWT}

Body:
(Empty)

Status-codes:
> 200 | 400 | 401 | 403 | 404 


### GET /v1/ctc/search/{needle}/{offset}/{limit}/
Pesquisa ctc pelo pf_id ou numero da ctc

> Quando needle for informado com o valor all, retornar todas as ctcs

> Quando pesquisar pelo numero da ctc, substituir "/" por "_" exemplo: 001/2020 -> 001_2020

 - Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
 - Verificar se já existe um documento de ctc ativo de acordo com o needle informado, caso não exista, retornar status-code 404
 - Retornar conforme o exemplo

Header:
> Authorization: Bearer {JWT}

Body:
{empty}

Response:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "ctcs": [
        {
          "ctc_id": "{snow-flake-id}",
          "pf_id": "{snow-flake-id}",
          "servidor_id": "{snow-flake-id}",
          "numero": "001/2020",
          "auth_key": "{6-byte-hex}",
          "destinatario": "IPREV",
          "fonte_informacao": "SECRETARIA MUNICIPAL DE ADMINISTRAÇÃO",
          "depto_responsavel": "DEPARTAMENTO DE RECURSOS HUMANOS",
          "depto_nome_responsavel": "(CARIMBO E ASSINATURA)",
          "orgao_responsavel": "SECRETARIA DE ADMINISTRAÇÃO",
          "orgao_nome_responsavel": "(CARIMBO E ASSINATURA)",
          "ug_nome_responsavel": "ANTONIO CONSELHEIRO",
          "obs": "SEM VALOR LEGAL",
          "url_pdf": "https://sa-east-1.amazonaws.com/",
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
              "ocorrencia": ""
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
              "tipo": "PCD_GRAVE"
            }
          ],
          "periodos_compreendidos": [
             {
               "inicio": "YYYY-MM-DD",
               "fim": "YYYY-MM-DD" 
             }
          ],
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      ],
      "total": 10,
      "next": false
    }
  }
}
```
Status-codes:
> 200 |  401 | 403 | 404

### GET /v1/ctc/validate/{auth_key}/
Retorna os dados da ctc passando a auth_key, usado para validação externa

 - Verificar se já existe um documento de ctc ativo com a auth_key informada, caso não exista, retornar status-code 404
 - Retornar conforme o exemplo

Header:
> Authorization: Bearer {JWT} // app token

Body:
{empty}

Response:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "ctc_id": "{snow-flake-id}",
      "pf_id": "{snow-flake-id}",
      "servidor_id": "{snow-flake-id}",
      "numero": "001/2020",
      "auth_key": "{6-byte-hex}",
      "destinatario": "IPREV",
      "obs": "SEM VALOR LEGAL",
      "url_pdf": "https://sa-east-1.amazonaws.com/",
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
          "ocorrencia": ""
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
          "tipo": "PCD_GRAVE"
        }
      ],
      "periodos_compreendidos": [
        {
          "inicio": "YYYY-MM-DD",
          "fim": "YYYY-MM-DD" 
        }
      ],
      "uupfid": "66eda041f016cc30f4987170ff0f9d",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  }
}
```
Status-codes:
> 200 |  403 | 404

### DELETE /v1/ctc/{ctc_id}/
Desativa um registro de ctc

 - Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
 - Verificar se existe um documento de ctc para o ctc_id informado, caso não exista, retornar status-code 404

Header:
> Authorization: Bearer {JWT}

Body:
{empty}

Response:
{empty}

Status-codes:
> 204 |  401 | 403 | 404
