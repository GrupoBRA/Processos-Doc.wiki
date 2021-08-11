# Abertura do processo

### POST /v1/processo/
Registra a abertura de um processo de concessão de benefício, seja aposentadoria ou pensão.

- Verificar se o usuário possui permissão para acessar este recurso ou retornar status-code 401
- Verificar na collection [processo](https://github.com/GrupoBRA/Processos-Doc/wiki/ProcessoModel) se  não existe um processo do mesmo tipo(tipo_processo) a ser aberto para o mesmo interessado(pf_id + servidor_id) com status diferente de ***IMPROCEDENTE_TCE*** ou ***DESATIVADO***, senão retornar status-code 409
- Verificar através [deste end-point](https://github.com/GrupoBRA/Rh-Doc/wiki/Extras#get-v2servidorextrasservidor_idpf_idpf_id_pensionista) que o servidor_id informado no payload não possui exoneração pelo motivo "E" ou retornar status-code 417.
- Verificar através do **_SimuladorService_** se o servidor atende aos requisitos de elegibilidade para o beneficio selecionado, senão retonar status-code 405
- Verificar se o número de processo já foi usado em outro processo (diferente de DESATIVADO) ou retornar 412
- Validar o input ou retornar status-code 406
- Inserir os dados na collection processo e retornar status-code 201
- Gerar todos os documentos automáticos desse processo, conforme a lista "***documentos_auto***" em [BeneficioModel](https://github.com/GrupoBRA/Processos-Doc/wiki/BeneficioModel)

Body: 
```Javascript
{
  "pf_id": "{snowflake_id}", // string(30)
  "servidor_id": "{snowflake_id}" // string(30)
  "pensionistas": [], // Lista de pf_ids dos pensionistas requerentes
  "requerente": "", // pf_id do requrente do processo, utilizado nos processos de pensão
  "tipo_processo": "aposentadoria", // string(30)
  "beneficio_id": "{snowflake_id}", // string(30) BeneficioModel
  "numero": "930/2020", // string(30) Não pode estar em uso por outro processo com status diferente de DESATIVADO
  "data_processo": "2020-01-31", // NÃO PODE ser MAIOR que a data atual
  "incapacidade_em_atividade": false, // bool - apenas para benefício de aposentadoria por incapacidade/invalidez
  "cid_incapacidade": "B260" // string - apenas para benefício de aposentadoria por incapacidade/invalidez
}
```

Resposta:
> 201 | 400 | 401 | 405 | 406 | 409

### PATCH /v1/processo/{processo_id}/meta/
Altera os meta-dados de um processo já aberto, seja aposentadoria ou pensão.

- Verificar se o usuário possui permissão para acessar este recurso ou retornar status-code 401
- Verificar na collection [processo](https://github.com/GrupoBRA/Processos-Doc/wiki/ProcessoModel) se  existe um processo registrado para a id informada, senão retornar status-code 404
- Verificar se o número da portaria informado já foi usado em outro processo, retornar status-code 412 caso verdadeiro
- Verificar se o número do oficio informado já foi usado em outro processo, retornar status-code 417 caso verdadeiro
- Validar o input ou retornar status-code 406
- Atualizar os dados no processo e retornar status-code 200.

Body: 
```Javascript
{
  "data_processo": "2020-01-31", // date
  "data_processo_docs": "2020-01-31", // date
  "data_portaria": "2020-05-31", // date
  "numero_portaria": "001/2020", //String
  "data_oficio": "2020-05-31", // date
  "numero_oficio": "001/2020", //String
  "data_concessao": "2020-01-31", // date
  "incapacidade_em_atividade": false, // bool - apenas para benefício de aposentadoria por incapacidade/invalidez
  "cid_incapacidade": "B260" // string - apenas para benefício de aposentadoria por incapacidade/invalidez
}
```

Resposta:
> 200 | 400 | 401 | 406 | 409

### PATCH /v1/processo/{processo_id}/status/
Altera o status de um processo já aberto, seja aposentadoria ou pensão.

- Verificar se o usuário possui permissão para acessar este recurso ou retornar status-code 401
- Verificar na collection [processo](https://github.com/GrupoBRA/Processos-Doc/wiki/ProcessoModel) se  existe um processo registrado para a id informada, senão retornar status-code 404
- Verificar se o status atual do processo é diferente do que está sendo inforamdo, senão retornar status-code 409
- Validar o input ou retornar status-code 406
- Atualizar os dados no processo e retornar status-code 200

Body: 
```Javascript
{
  "status": "DEFERIDO" // string(30): ABERTO|DEFERIDO|ENVIADO_TCE|INDEFERIDO_TCE|IMPROCEDENTE_TCE|HOMOLOGADO_TCE
}
```

Resposta:
> 200 | 400 | 401 | 406 | 409

### DELETE /v1/processo/{processo_id}/remover/
Remove um processo da listagem de processos, seja aposentadoria ou pensão.

- Verificar se o usuário possui permissão para acessar este recurso ou retornar status-code 401
- Verificar na collection [processo](https://github.com/GrupoBRA/Processos-Doc/wiki/ProcessoModel) se  existe um processo registrado para a id informada, senão retornar status-code 404
- Atualizar a collection para que o processo fique com status de _**DESATIVADO**_, e retornar status-code 204.

Resposta:
> 200 | 400 | 401 | 406 | 409

---

# Listagem dos processos

### GET /v1/processo/{offset}/{limit}/

Lista todos os processos de uma entidade de uma forma paginada, sem aplicar nenhum filtro.

- Verificar se o usuário possui permissão para acessar este recurs, senão retornar status-code 401
- Recuperar todos os processos da a entidade concessora com status diferente de "***DESATIVADO***", conforme o Token do usuário e parâmetros de paginação ***offset*** e ***limit*** na url
- Verificar se existe ao menos 1(um) processo a ser listado, senão retornar status-code 404
- Retornar os dados conforme o modelo abaixo:

Header:

> Authorizarion: Bearer {JWT}

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "processos": [
        {
          "processo_id": "{snowflake_id}",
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
      ],
      "total": 10,
      "next": true
    }
  }
}
```
> 200 | 401 | 403 | 404


### GET /v1/processo/{processo_id}/

Lista todos os dados de um processo pela sua id.

- Verificar se o usuário possui permissão para acessar este recurs, senão retornar status-code 401
- Verificar se existe na collection processo um regitro para a id informada na url, senão retornar status-code 404
- Retornar os dados conforme o modelo abaixo:

Header:

> Authorizarion: Bearer {JWT}

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "tipo_processo": "aposentadoria",
      "beneficio_id": "{snowflake_id}",
      "interessado": {
        "pf_id": "{snowflake_id}",
        "servidor_id": "{snowflake_id}",
        "pensionistas": []
      },
      "meta_processo": {
        "numero": "930/2020",
        "data_processo": "2020-01-01",
        "data_processo_docs": "2020-01-01",
        "data_portaria": "2020-15-01",
        "numero_portaria": "001/2020", //String
        "data_oficio": "2020-15-01", // date
        "numero_oficio": "001/2020", //String
        "data_concessao": "2020-31-01",
        "uupfid": "{snowflake_id}",
        "data_hora": "2018-03-30T00:00:00.000Z"
      },
      "meta_beneficio_processo": {
        "incapacidade_em_atividade": false,
        "cid_incapacidade": null,
        "uupfid": "{snowflake_id}",
        "data_hora": "2018-03-30T00:00:00.000Z"
      },
      "status": {
        "id": "DEFERIDO",
        "uupfid": "{snowflake_id}",
        "data_hora": "2020-01-01 00:00:00"
      },
      "documentos": [
        {
          "id": "{snowflake_id}",
          "titulo": "Declaração de acordo e ciência",
          "tipo": "auto",
          "obrigatorio": true,
          "ordem": 0,
          "active": true,
          "uupfid": "{snowflake_id}",
          "data_hora": "2020-01-01 00:00:00"
        },
      ],
      "arquivos": [
        {
          "id": "{snowflake_id}",
          "ordem": 1,
          "nome": "copia_do_RG_frente_verso.jpg",
          "active": true,
          "uupfid": "{snowflake_id}",
          "data_hora": "2020-01-01 00:00:00"
        },
      ],
      "author": {
        "uupfid": "66eda041f016cc30f4987170ff0f9d",
        "data_hora": "2018-03-30T00:00:00.000Z"
      }
    }
  }
}
```
> 200 | 401 | 403 | 404

### POST /v1/processo/search/{offset}/{limit}/

Executa uma busca entros todos os processos da entidade aplicando os criterios informados pelo usuário e retorna os resultados de forma paginada.

- Verificar se o usuário possui permissão para acessar este recurs, senão retornar status-code 401
- Recuperar todos os processos da a entidade concessora com status diferente de "***DESATIVADO***", conforme o Token do usuário e parâmetros de busca: 
    * Número do processo
    * Status do processo
    * pf_id do interessado
    * Tipo de processo(aposentadoria/pensão)
    * Id benefício(regras de aposentadoria/pensão)
    * Intervalos de data de abertura
    * O parâmetros acima são culmulativos, ou seja, para um registro ser listado ele deve coincidir com a busca de todos os parâmetros informados.
- Verificar se existe ao menos 1(um) processo a ser listado, senão retornar status-code 404
- Retornar os dados conforme o modelo abaixo e os critérios de paginação na url:

Header:

> Authorizarion: Bearer {JWT}

> Content-type: {SHA1-Payload}

Body:
```Javascript
/** 
	Todos os campos são opcionais, mas devem ser informados null ou vazios, quando o usuário ignorá-los.
*/

{
   "numero": "001/2020",
   "status": "ENVIADO_TCE",
   "pf_id": "{snowflake_id}",
   "tipo_processo": "aposentadoria",
   "beneficio_id": "{snowflake_id}",
   "data_abertura": {
     "start": "2020-01-01",
     "end": "2020-01-31"
   }
}
```
Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "processos": [
        {
          "processo_id": "{snowflake_id}",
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
      ],
      "total": 10,
      "next": true
    }
  }
}
```
> 200 | 401 | 403 | 404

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
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      {
        "documento_id": "{snowflake_id}",
        "uupfid": "{snowflake_id}",
        "data_hora": "{%Y-%m-%d %H:%M:%S}",
      }
    }
  }
}
```
> 201 | 400 | 401 | 403 | 404 | 406


### GET /v1/documento/{documento_id}/

Lista os meta-dados e conteúdos de um documento e suas revisões anteriores pela id.

- Verificar se o usuário possui permissão para acessar este recurs, senão retornar status-code 401
- Verificar se existe na collection documento um registro para a id informada na url, senão retornar status-code 404
- Retornar os dados conforme o modelo abaixo, sendo que os dados nos campos "***titulo***" e "***content***" devem ser os da última revisão do documento, que não deve estart presente no array "revisoes":

Header:

> Authorizarion: Bearer {JWT}

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "logomarca": true,
      "tipo": "auto|input",
      "titulo": "Documento do usuário",
      "content": "{long_text}",
      "uupfid": "{snowflake_id}",
      "data_hora": "2018-03-30T00:00:00.000Z",
      "revisoes": [
        {
          "id": "{3-bytes-hex}",
          "uupfid": "{snowflake_id}",
          "data_hora": "2018-03-30T00:00:00.000Z"
        }
      ]
    }
  }
}
```
> 200 | 401 | 403 | 404

### POST /v1/documento/{documento_id}/revisao/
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
  "logomarca": false,
  "titulo": "Requerimento de aposentadoria",
  "content": "" // Texto completo podendo conter HTML/CSS
}
```
Resposta:

> 200 | 400 | 401 | 403 | 404 | 406

### GET /v1/documento/{documento_id}/revisao/{revisao_id}/

Lista os dados de uma revisão específica de um documento pela id.

- Verificar se o usuário possui permissão para acessar este recurs, senão retornar status-code 401
- Verificar se existe na collection documento um registro para a id informada na url, senão retornar status-code 404
- Verificar se o documento localizado possui uma revisão com a id informada na url, senão retornar status-code 405
- Retornar os dados conforme o modelo:

Header:

> Authorizarion: Bearer {JWT}

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "logomarca": true,
      "titulo": "Documento",
      "content": "{long text}"
      "uupfid": "{snowflake_id}",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  }
}
```
> 200 | 401 | 403 | 404


### POST /v1/documento/{documento_id}/reconstruir-auto/
Reprocessa um documento automatizado que foi gerado a partir de templates pré-configurados, carregando valores atualizados para todas as variáveis presentes no template.

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar na collection [documento](https://github.com/GrupoBRA/Processos-Doc/wiki/DocumentoModel) se existe um registro para  a id informada ou retornar 404
- Verificar se o documento localizado é do tipo "auto" ou "auto_input", senão retornar status-code 405
- Executar o procedimento para processamento de documentos a partir de um template, apenas para este documento.

Header: 
> Authorizarion: Bearer {JWT}

Body:
(empty)

Resposta:

> 200 | 400 | 401 | 403 | 404 | 406

### DELETE /v1/processo/{processo_id}/documento/{documento_id}/
Desativa o vinculo entre um documento e um processo

- Verificar se o usuário possui permissão para acessar este recurs, senão retornar status-code 401
- Verificar na collection [processo](https://github.com/GrupoBRA/Processos-Doc/wiki/DocumentoModel) se existe um registro ativo para  a processo_id informada, senão retornar 404
- Verificar no documento encontrado se existe um registro ativo para a documento_id informada, senão retornar status-code 405
- Verificar se o objeto do documento encontrado no processo possui valor "_**false**_" para o campo "obrigatorio", senão retornar status-code 412
- Atualizar o documento desativando o registro da documento_id informada

Header: 
> Authorizarion: Bearer {JWT}

Resposta:
(empty)

Resposta:

> 204 | 401 | 403 | 404 | 405 | 412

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

> 200 | 401 | 403 | 404 | 405

### POST /v1/processo/{processo_id}/documento/imprimir/
Gera um arquivo PDF a partir dos conteúdos dos documentos e arquivos informados e o disponibiliza para download.

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar na collection [documento](https://github.com/GrupoBRA/Processos-Doc/wiki/DocumentoModel) se existe um registro para  as ids informadas ou retornar 404
- Executar o procedimento para gerar PDF a partir de um ou mais documentos de texto com logomarca da entidade e numeração de páginas.

Header: 
> Authorizarion: Bearer {JWT}

> Content-type: {SHA1-Payload}

Body:
```Javascript
[
  {documento_id},
  {arquivo_id},
  {documento_id}
  //...
]
```

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "url_pdf": "{URL_ENCURTADA_BITLY}"
    }
  }
}
```

> 200 | 400 | 401 | 403 | 404

### PATCH /v1/processo/{processo_id}/documento/reordenar/
Atualiza a ordem de exibição dos documentos e arquivos de um processo

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar na collection [processo](https://github.com/GrupoBRA/Processos-Doc/wiki/ProcessooModel) se existe um registro para cada uma das ids informadas ou retornar 404
- Alterar o valor para o campo "ordem" de cada um dos documentos/arquivos, conforme o input. A alteração deve ser executada ***in-place***, sem a necessidade de criar um histórico da alteração. Os documentos/arquivos que não estiverem na lista, são os inativos e não devem ser alterados.

Header: 
> Authorizarion: Bearer {JWT}

> Content-type: {SHA1-Payload}

Body:
```Javascript

{
  {documento_id}: 0,
  {documento_id}: 1,
  {arquivo_id}: 2,
  {documento_id}: 3,
  //...
}
```

Resposta:

> 200 | 400 | 401 | 403 | 404 | 406

---

# Arquivos do Processo

### POST /v1/processo/{processo_id}/arquivo/
Vincula um arquivo de documento a um processo

- Verificar se o usuário possui permissão para acessar este recurs, senão retornar status-code 401
- Validar o input ou retornar status-code 406
- Insere os dados do arquivo enviado no array "arquivos" da collection [processo](https://github.com/GrupoBRA/Processos-Doc/wiki/ProcessoModel)

Header: 
> Authorizarion: Bearer {JWT}

> Content-type: {SHA1-Payload}

Body:
```Javascript
{
  "file_id": "{snowflake_id}", // string(30)
  "nome": "copia_do_rg" // string(255)
}
```
Resposta:

> 201 | 401 | 403 | 404 

### POST /v1/processo/{processo_id}/arquivos/
Vincula vários arquivos de documentos a um processo

- Verificar se o usuário possui permissão para acessar este recurs, senão retornar status-code 401
- Validar o input ou retornar status-code 406
- Insere os dados dos arquivos enviados no array "arquivos" da collection [processo](https://github.com/GrupoBRA/Processos-Doc/wiki/ProcessoModel)

Header: 
> Authorizarion: Bearer {JWT}

> Content-type: {SHA1-Payload}

Body:
```Javascript
[
  {
    "file_id": "{snowflake_id}",
    "nome": "copia_do_rg"
  }
]
```
Resposta:

> 201 | 401 | 403 | 404 

### PATCH /v1/processo/{processo_id}/arquivo/{file_id}/renomear/
Altera o nome de exibição de arquivo já vinculado a um processo

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar na collection [processo](https://github.com/GrupoBRA/Processos-Doc/wiki/DocumentoModel) se existe um registro ativo para  a processo_id informada, senão retornar 404
- Verificar no documento encontrado se existe um registro ativo para a file_id informada, senão retornar status-code 405
- Validar o input ou retornar status-code 406
-   Atualizar o nome do arquivo in-place

Header: 
> Authorizarion: Bearer {JWT}

> Content-type: {SHA1-Payload}

Body:
```Javascript
{
  "nome": "Cópia do RG do Servidor"
}
```
Resposta:

> 200 | 401 | 403 | 404 | 405

### DELETE /v1/processo/{processo_id}/arquivo/{file_id}/
Desativa o vinculo entre um arquivo e um processo

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar na collection [processo](https://github.com/GrupoBRA/Processos-Doc/wiki/DocumentoModel) se existe um registro ativo para  a processo_id informada, senão retornar 404
- Verificar no documento encontrado se existe um registro ativo para a documento_id informada, senão retornar status-code 405
- Atualizar o documento desativando o registro da file_id informada

Header: 
> Authorizarion: Bearer {JWT}

Resposta:
(empty)

Resposta:

> 204 | 401 | 403 | 404 | 405

### HEAD /v1/processo/{processo_id}/arquivo/{file_id}/
Recria o vinculo entre um arquivo e um processo

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar na collection [processo](https://github.com/GrupoBRA/Processos-Doc/wiki/DocumentoModel) se existe um registro ativo para  a processo_id informada, senão retornar 404
- Verificar no documento encontrado se existe um registro ***inativo*** para a file_id informada, senão retornar status-code 405
- Atualizar o documento reativando o registro da documento_id informada

Header: 
> Authorizarion: Bearer {JWT}

Resposta:
(empty)

Resposta:

> 200 | 401 | 403 | 404 | 405

---

# Numeração do Processo

### GET /v1/processo/numero/
Retorna e reserva o número disponível para criação do próximo processo

- Verificar se o usuário possui permissão para acessar este recurs, senão retornar status-code 401
- Recuperar o próximo número de processo para a entidade concessora, conforme o Token do usuário e reservar esse número para que na próxima requisição a este end-point ele não esteja mais disponível.
- Retornar os dados conforme o modelo abaixo:

Header: 
> Authorizarion: Bearer {JWT}

Resposta:
```Javascript
{
  "success": true,
  "data": {
    "ProcessosAPI": {
      "numero": "001"
    }
  }
}
```
> 200 | 401 | 403 

### HEAD /v1/processo/numero/{numero}/disponibilidade/
Verifica se um número de processo informado manualmente pelo usuário está disponível para utilização.

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar na collection [NextNumber](https://github.com/GrupoBRA/Processos-Doc/wiki/NextNumberModel) a disponibilidade do número informado, caso não disponível retornar 409
- Retornar apenas status-code 200, sem conteúdo.

Header: 
> Authorizarion: Bearer {JWT}

Resposta:
(empty)

Resposta:

> 200 | 401 | 403 | 404 | 409
