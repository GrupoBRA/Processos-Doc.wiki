# Objetivo

Implementar solução para criação, armazenamento e verificação de assinatura digital nos documentos emitidos e anexados à processos digitais através da app Processos no OnyxERP®.

# Especificações
Ao gerir um processo de concessão de benefícios na app Processos, o usuário terá acesso às interfaces para criação e verificação de assinaturas digitais nos documentos do referido processo de concessão.

### Assinatura
O fluxo para criação de assinaturas digitais se dará da seguinte maneira:
1. Solicitante: Ao selecionar um documento para assinatura, o usuário será apresentado com um modal para informar os dados de identificação e contato do(s) signatário(es).
   * Permite buscar outros cadastros do OnyxERP® por CPF.
   * Exibe campos para cadastrar um usuário externo: Nome, CPF, Email.
2. Sistema: Envia informações para o email informado de cada um dos signatários com um link para confirmação dos dados e assinatura no documento. *A partir deste momento o documento NÃO PODERÁ mais sofrer alterações*
3. Signatário: Ao clicar no link recebido via email, ele será direcionado a uma página específica para conferência do documento e confirmação da assinatura.
   * Caso o signatário seja usuário do OnyxERP®, ele deverá se autenticar para ver/assinar o documento.
   * Caso o signatário não seja usuário do OnyxERP®, ele deverá cadastrar uma senha de usuário signatário e confirmar os demais dados fornecidos pelo Solicitante: nome, data de nascimento, CPF e telefone (opcional).
4. Signatário: Ao clicar em "assinar", serão exibidos os dados de contato para confirmação e em seguida uma tela para informação do código OTP.
   * O signatário poderá escolher o método para envio do código OTP: email ou SMS.
5. Sistema: Envia um código de verificação OTP para o signatário via email/SMS.
6. Signatário: Informa o código OTP recebido via email/SMS e em seguida é apresentado com uma tela do documento já assinado por ele e as demais assinaturas já realizadas, caso existam, e o LOG de atualizações das assinaturas do documento*.
7. Sistema: Após a conclusão de todos os signatários, o arquivo é selado para novas alterações, somente a versão assinada do arquivo passa a ser disponibilizada no sistema e os arquivos com as evidências de assinaturas são criados e anexados ao PDF.

(*) O documento com as assinaturas só será exibido quando todos os signatários completarem o processo de assinatura, a fim de se garantir a integridade do arquivo assinado.

### Verificação do documento
1. Usuário: Acessa uma SPA (`single-page-application`) com a identidade visual da app Processos, mas sem acesso aos demais recursos.
2. Usuário: Faz o upload do PDF supostamente assinado pelo Assinador Digital para verificação.
3. Sistema: extrai o arquivo de evidências do PDF e executa o procedimento de validação do arquivo contra as evidências.
   * Se o arquivo for válido: O sistema exibe uma página com as informações da assinatura do arquivo e seus signatários, checksum e data/hora de assinatura.
   * Senão, o sistema exibe uma mensagem informando que o arquivo não foi assinado pela app Processos, foi adulterado ou encontra-se corrompido.

# Infra
## Banco de Dados
Para dar suporte à esta funcionalidade, serão criadas as seguintes collections no MongoDB.
### Assinaturas(`assinatura`)

| Field                | Type         | Constraints                |
|----------------------|--------------|----------------------------|
| id                   | Integer      | PRIMARY KEY                |
| oid                  | String       | NOT NULL, INDEX            |
| oeid                 | String       | NOT NULL, INDEX            |
| signatarios          | Array*       | NOT NULL                   |
| signature            | Boolean      | NOT NULL DEAFULT FALSE     |
| evidence             | Object**     | NULL DEFAULT {}            |
| tipo                 | String       | NOT NULL ENUM('D', 'A')*** |
| logs                 | Array****    | NOT NULL                   |
| data_hora            | DateTime     | NOT NULL                   |
| uupfid               | String       | NOT NULL, INDEX            |
| documento_arquivo_id | String       | FK(documento/arquivo)      |

(*) `Array` de _Objects_ com os seguintes campos:
| Field                | Type         | Constraints |
|----------------------|--------------|-------------|
| nome_completo        | String       | NOT NULL    |
| role                 | String       | NOT NULL    |
| cpf                  | String       | NOT NULL    |
| email                | String       | NOT NULL    |
| telefone             | String       | NULL        |
| codigo_acesso        | String       | NULL        |
| codigo_assinatura    | String       | NULL        |
| pf_id                | String       | NULL        |

(**) `Object` com os seguintes campos:
```JSON
{
  "document": "87e89590-9c7b-4aad-ad08-c1a6ee002aaa.pdf",
  "sha256": "aY9TBvCFEU38eQQGGbeSbM36tGcsRW4AVw4S+EWoajQ=",
  "signature": "i2hy0s0exfNpLu/M0zaCoazrAoRny+U1F9kcVnFiyOTU3pRZStBGQ91c1xRiW4SEJgXCnb38QHhjm1ZQOHDuqCJ0CZzCRbSmC...",
  "timestamp": "2025-09-06T15:17:49.390497Z",
  "signers": [
    {
      "full_name": "Francisco Ciência de Assis França",
      "document_number_masked": "XXX.XXX.XXX-02",
      "document_type": "CPF",
      "role": "Interessado",
      "user_id": "<pf_id>",
      "timestamp_utc": "2025-09-05T23:02:21.865485+00:00",
      "identity_validation": {
        "method": "password",
        "provider": "onyxerp",
        "result": "passed"
      },
      "authentication": {
        "auth_result": "success",
        "primary": "password",
        "secondary": "email_otp"
      },
      "device": {
        "ip": "200.150.100.33",
        "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/85.0.4183.121 Safari/537.36",
        "device_id": "device_654321"
      }
    }
  ],
  "algorithm": "RSASSA_PKCS1_V1_5_SHA_256",
  "public_key": "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAtyuFMUDVln9vMXm8OKWQwTk9NQw0QWW5qgjloSfpZn8N/EoXiJ9gI..."
}
```

(***) Documento ou Arquivo


(****) `Array` de _Objects_ com os seguintes campos:
```JSON
{
  "acao": "solicitou_assinatura | visualizou_documento | assinou_documento | documento_selado",
  "device": {
    "ip": "200.150.100.33",
    "user_agent": "Custom Python Script",
    "device_id": "device_654321"
  },
  "uupfid": "1701234567890123456",
  "data_hora": "2025-09-06T15:17:49.390497Z"
}
```

## Endpoints

### Novos
#### POST /v1/assinatura/
Recebe os dados do documento/arquivo (objeto) a ser assinado, os dados dos signatários e inicia um processo de coleta de assinaturas para este objeto.

1. Verifica se o objeto está bloqueado para alterações (já assinado), caso esteja, retorna status 409.
2. Cria o `document` na _collection_ `assinatura` com os dados dos signatários e objeto.
3. Envia um email para cada signatário com as instruções para visualização e assinatura do documento.
4. Retorna a resposta de sucesso no seguinte formato abaixo.

Request:
```JSON
{
  "documento_arquivo_id": "1701234567890123456",
  "tipo": "documento | arquivo",
  "signatarios": [
    {
      "pf_id": "1234567890123456789",
      "nome_completo": "Francisco Ciência de Assis França",
      "cpf": "12345678901",
      "email": "signatario@example.com",
      "telefone": "11987654321"
    }
  ]
}
```

Response:
```JSON
{
  "status": true,
  "documento_arquivo_id": "1701234567890123456",
  "tipo": "documento | arquivo",
  "signatarios": [
    {
      "pf_id": "1234567890123456789",
      "nome_completo": "Francisco Ciência de Assis França",
      "cpf": "12345678901",
      "email": "signatario@example.com",
      "telefone": "11987654321",
      "status": "notificado"
    }
  ]
}
```
Status-codes:
> 201 | 403 | 409

#### GET /v1/assinatura/{documento_arquivo_id}/
Endpoint para listar os dados do objeto a ser ou já assinado para usuários autenticados

1. Verifica se existe um registro de assinatura para o `documento_arquivo_id` especificado ou retorna status 404
2. Lista os dados conforme o exemplo no próximo endpoint.

Status-codes:
> 200 | 403 | 404

#### POST /v1/external-access/assinatura/{documento_arquivo_id}/
Endpoint para listar os dados do objeto a ser ou já assinado para os signatários que o acessarem através do link enviado via email

1. Verifica se o `pf_id` informado está listado como signatário do objeto, caso não esteja, retorna status 406.
2. Verifica se o `código_acesso` informado pertence ao `pf_id` informado como signatário do objeto, caso contrário, retorna status 403.
3. Lista os dados conforme o exemplo abaixo.

Request:
```JSON
{
    "pf_id": "1234567890123456789",
    "codigo_acesso": "901304"
}
```

Response:
```json
{
  "tipo": "documento | arquivo",
  "status": "aberto | selado",  // Aguardando assinaturas pendentes | todos assinaram
  "url_arquivo_pdf": "https://...",
  "signatarios": [
    {
      "pf_id": "1234567890123456789",
      "nome_completo": "Francisco Ciência de Assis França",
      "cpf": "12345678901",
      "email": "signatario@example.com",
      "telefone": "11987654321",
      "status": "notificado"
    }
  ]
}
```
Status-code:
> 201 | 403 | 404 | 406

#### PATCH /v1/external-access/assinatura/{documento_arquivo_id}/codigo/
Endpoint para um signatário solicitar o código OTP para registro de sua assinatura no objeto.

1. Verifica se o objeto está bloqueado para alterações (já assinado), caso esteja, retorna status 409.
2. Verifica se o `pf_id` informado está listado como signatário do objeto, caso não esteja, retorna status 406.
3. Verifica se o `código_acesso` informado pertence ao `pf_id` informado como signatário do objeto, caso contrário, retorna status 403.
4. Lista os dados conforme o exemplo abaixo.

Request:
```JSON
{
    "pf_id": "1234567890123456789",
    "codigo_acesso": "901304",
    "telefone": "81988887777"
}
```

Response:
(empty)

Status-code:
> 200 | 403 | 404 | 406

#### PATCH /v1/external-access/assinatura/{documento_arquivo_id}/assina/
Endpoint para um signatário informar o código OTP enviado via email/SMS e confirmar a sua assinatura no objeto.

1. Verifica se o objeto está bloqueado para alterações (já assinado), caso esteja, retorna status 409.
2. Verifica se o `pf_id` informado está listado como signatário do objeto, caso não esteja, retorna status 406.
3. Verifica se o `código_acesso` informado pertence ao `pf_id` informado como signatário do objeto, caso contrário, retorna status 403.
4. Lista os dados conforme o exemplo abaixo.

Request:
```JSON
{
    "pf_id": "1234567890123456789",
    "token_assinatura": "901304"
}
```

Response:
(empty)

Status-code:
> 200 | 403 | 404 | 406

#### GET /v1/external-access/assinatura/{documento_arquivo_id}/verifica/
Lista os dados de um objeto já assinado para verificação de autenticidade.

1. Cria o `document` na _collection_ `assinatura` com os dados dos signatários e objeto.
3. Envia um email para cada signatário com as instruções para visualização e assinatura do documento.
4. Retorna a resposta de sucesso no seguinte formato abaixo.

Response:
```JSON
{
  "status": true,
  "documento_arquivo_id": "1701234567890123456",
  "tipo": "documento | arquivo",
  "signatarios": [
    {
      "pf_id": "1234567890123456789",
      "nome_completo": "Francisco Ciência de Assis França",
      "cpf": "12345678901",
      "email": "signatario@example.com",
      "telefone": "11987654321",
      "status": "notificado"
    }
  ]
}
```
Status-codes:
> 201 | 403 | 409

### Alterações
- Alteração nos endpoints [GET /v1/processo/{processo_id}/](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#get-v1processoprocesso_id) e [GET /v1/documento/{documento_id}/ ](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#get-v1documentodocumento_id) para incluir informações de assinaturas nos itens dos arrays `documentos` e `arquivos`, cruzando suas ids com a FK na collection `assinaturas`.
- Alteração no endpoint [POST /v1/documento/{documento_id}/revisao/](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1documentodocumento_idrevisao), [POST /v1/documento/{documento_id}/reconstruir-auto/](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1documentodocumento_idreconstruir-auto) e [PATCH /v1/processo/{processo_id}/arquivo/{file_id}/renomear/](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#patch-v1processoprocesso_idarquivofile_idrenomear) para bloquear alterações em um documento já assinado.
