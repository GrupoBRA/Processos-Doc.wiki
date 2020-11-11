### GET /v1/CID/search/{needle}/

Pesquisa uma doença do Código Internacional de Doenças.
  
1. Pesquisar na collection [CID](https://github.com/GrupoBRA/Processos-Doc/wiki/CidModel) pelo valor informado em ***needle*** nos campos "subcategoria", "descricao_abreviada" ou "descricao_completa" se ao menos um documento é encontrado;
   * Somente pesquisar no campo "subcategoria" se ***{needle}*** der match na regex "\^[A-z]{1}[0-9]{2}(\.?[0-9]{1})?$"
    * _Caso nenhum documento seja encontrado, retornar status code 404;_
2. Listar os dados dos documentos localizados no passo 1 conforme o exemplo abaixo. 
3. Ao listar cada documento, verificar se o OID presente no token do usuário ou a keyword "ALL" está presente no array "integralidade_orgaos", se um dos 2 casos for verdadeiro, retonar o campo "integral" com valor "*true*", senão "*false*".

Header:
> Authorizarion: Bearer {JWT}
 
Resposta:

```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": [
      {
        "subcategoria": "B260",
        "sexo": "M",
        "obito": false,
        "descricao_abreviada": "B26.0 Orquite p/caxumba",
        "descricao_completa": "Orquite por caxumba [parotidite epidêmica]",
        "integralidade": false
      }
    ]
  }
}
```
> 200 | 403 | 404


### PATCH /v1/CID/{cid}/integralidade/

Marca uma CID como integral

1. Verificar no token se o usuário possui permissão de "SuperUsuario".

    * _Caso não possua, retornar status code 401;_

2. Verificar se existe na collection "CID" um documento com a chave "subcategoria" com valor correspondente ao informado na url.

    * _Caso não exista, retornar status code 404;_

3. Atualizar o documento encontrado, conforme o campo do payload.

4.  Se a keyword "ALL" for informada no campo "integralidade_orgaos", então o array deve ser sobreescrito no documento, caso contrário, o oid informado deve ser adicionar no final do array.


Header:
> Authorizarion: Bearer {JWT}

Body:
```Javascript
{
  "integralidade_orgaos": [
    "ALL"
  ]
}
```

Resposta:

> 200 | 401 |  404 | 409 
