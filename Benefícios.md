# Listagem dos benefícios concedidos por uma entidade

### GET /v1/configuracoes/beneficios/{tipo}/
Lista todos os benefícios concedidos por uma entidade filtrando por tipo(aposentadoria/pensão)

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Recuperar todos os benefícios configurados para a entidade na collection "***[benefício](https://github.com/GrupoBRA/Processos-Doc/wiki/BeneficioModel)***" com status diferente de "DESATIVADO", conforme o Token do usuário e parâmetro tipo informado na url
- Verificar se existe ao menos 1(um) registro a ser listado, senão retornar status-code 404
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
        "beneficio_id": "{snowflake_id}",
        "tipo_beneficio": "aposentadoria",
        "nome_beneficio": "Aposentadoria Compulsória",
        "author": {
          "uupfid": "66eda041f016cc30f4987170ff0f9d",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      }
    ]
  }
}
```

> 200 | 401 | 403 | 404

