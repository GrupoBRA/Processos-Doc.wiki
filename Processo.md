# Processo

# Documentos do Processo

### POST /v1/processo/{processo_id}/documento/
Cria um documento novo e o vincula a um processo

- Verificar se o usuário possui permissão para acessar este recurs, senão retornar status-code 401
- Validar o input ou retornar status-code 406
-   Inserir os dados na collection  [documento](https://github.com/GrupoBRA/Processos-Doc/wiki/DocumentoModel)
- Insere os dados do documento criado no array "documentos" da collection [processo](https://github.com/GrupoBRA/Processos-Doc/wiki/ProcessoModel)

Header: 
> Authorizarion: Bearer {JWT}

> Content-type: {SHA1-Payload}

Body:
```Javascript
{
  "titulo": "Declaração de não acúmulo de cargos", // string(100)
  "content": "" // Texto completo podendo conter HTML/CSS
}
```
Resposta:

> 201 | 401 | 403 | 404 

### POST /v1/processo/{processo_id}/documento/{documento_id}/revision/
Cria uma nova revisão para um documento já existente de um processo

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar na collection [documento](https://github.com/GrupoBRA/Processos-Doc/wiki/DocumentoModel) se existe um registro para  as ids informadas ou retornar 404
- Validar o input ou retornar status-code 406
-   Atualizar o documento criando uma nova revisão com os dados informados

Header: 
> Authorizarion: Bearer {JWT}

> Content-type: {SHA1-Payload}

Body:
```Javascript
{
  "titulo": "Requerimento de aposentadoria",
  "content": "" // Texto completo podendo conter HTML/CSS
}
```
Resposta:

> 200 | 401 | 403 | 404 

### DELETE /v1/processo/{processo_id}/documento/{documento_id}/
Desativa o vinculo entre um documento e um processo

- Verificar se o usuário possui permissão para acessar este recurs, senão retornar status-code 401
- Verificar na collection [processo](https://github.com/GrupoBRA/Processos-Doc/wiki/DocumentoModel) se existe um registro ativo para  a processo_id informada, senão retornar 404
- Verificar no documento encontrado se existe um registro ativo para a documento_id informada, senão retornar status-code 405
- Atualizar o documento desativando o registro da documento_id informada

Header: 
> Authorizarion: Bearer {JWT}

Resposta:
(empty)

Resposta:

> 204 | 401 | 403 | 404 

### HEAD /v1/processo/{processo_id}/documento/{documento_id}/
Recria o vinculo entre um documento e um processo

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar na collection [processo](https://github.com/GrupoBRA/Processos-Doc/wiki/DocumentoModel) se existe um registro ativo para  a processo_id informada, senão retornar 404
- Verificar no documento encontrado se existe um registro ***inativo*** para a documento_id informada, senão retornar status-code 405
- Atualizar o documento reativando o registro da documento_id informada

Header: 
> Authorizarion: Bearer {JWT}

Resposta:
(empty)

Resposta:

> 200 | 401 | 403 | 404 