Collection que fará um cache dos dados da SocialAPI, RhAPI e GovAPI.
Também será indicado na collection quais as informações - static_data - que impactam na aplicabilidade do beneficio e sendo assim não podem ser atualizadas uma vez que o processo foi iniciado

``` Javascript
{
  "id": "{snow_flake}",
  "pf_id": "66eda041f016cc30f4987170ff0f9d",
  "servidor_id": "66eda041f016cc30f4987170ff0f9d",
  "data_hora": "2018-03-30T00:00:00.000Z",
  "applicable": true,
  "social_data": {  // contera o retorno exato do social exchange
    "pf_id": "e95b6c032f7af21dc24d3e1f60a810",
    "nome": "Feliphe Augusto Bueno",
    "cpf": "02401627146",
    "foto_url": null,
    "nome_social": "Mago",
    "nascimento": "1991-02-05",
    "obito": "2142-12-01",
    "sexo": "m6rj36",
    "estado_civil": "krcd3f",
    "escolaridade": "t0bnoy"
  },
  "rh_data": {  // contera o retorno exato da rh exchange
    "pf_id": "4782477959305283505",
    "servidor_id": "5167190947462112861",
    "movimento_id": "5167190903357308571",
    "matricula": "2142",
    "categoria_cod": 1
  },
  "gov_data": {  // contera o retorno exato do gov exchange
    "cargos": [
      {
        "cargo_id": "{id}",
        "cargo": "Título do cargo",
        "cbo": "CBO"
      }
    ],
    "lotacoes": [
      {
        "lotacao_id": "{id}",
        "lotacao": "Título da lotação"
      }
    ]
  },
  "static_data": {
    "social": {
      "data_nascimento": {
        "data_nascimento": "%Y-%m-%d",  // valor do campo que não será atualizado
        "exchange_location": "nascimento"  // onde está localizado no exchange
      },
      "pcd": {
        "pcd": {  // caso o valor seja um objeto, cada um de seus atributos será levado em consideração
          "pne": "i9s723",
          "pne_data": "2020-01-01",
          "pne_grau": "PCD_*"
        },
        "exchange_location": "bio"
      }
    },
    "rh": {
      "data_admissao": {
        "data_admissao": "%Y-%m-%d",
        "exchange_location": "data_movimento"
      },
      "magisterio": {
        "magisterio": true,
        "exchange_location": "extras__efetivo_magesterio"  // quando for um atributo de outro atributo usar o seprador "__" para indicar a localização
      },
      "agentes_nocivos": {
        "agentes_nocivos": true,
        "exchange_location": "extras__efetivo_magesterio"
      }
    }
  }
}
```