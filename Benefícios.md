# Listagem dos benefícios concedidos por uma entidade

### GET /v1/configurações/benefícios/{tipo}/
Lista todos os benefícios concedidos por uma entidade filtrando por tipo(aposentadoria/pensão)

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Recuperar todos os benefícios configurados para a entidade na collection "***[benefício](https://github.com/GrupoBRA/Processos-Doc/wiki/BeneficioModel)***" com status diferente de "DESATIVADO", conforme o Token do usuário e parâmetro tipo informado na url
- Verificar se existe ao menos 1(um) processo a ser listado, senão retornar status-code 404
- Retornar os dados conforme o modelo abaixo:

Header:

> Authorizarion: Bearer {JWT}

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": [
      {
        "numero": "930/2020",
        "data_processo": "2020-01-01",
        "tipo_processo": "aposentadoria",
        "beneficio_id": "{snowflake_id}",
        "status": "DEFERIDO",
        "interessado": {
          "pf_id": "{snowflake_id}",
          "servidor_id": "{snowflake_id}",
          "pensionistas": []
        }
      }
    ]
  }
}
```

> 200 | 401 | 403 | 404

