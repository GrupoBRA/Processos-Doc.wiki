# Entidade

### Criação

 * [Criar Entidade](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#post-v1settingentity)
 * [Atualizar Entidade](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#patch-v1settingentity)
 * [Listar Entidade](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#get-v1settingentity)

### Administração

 * [Adicionar Admin](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#post-v1settingentityadminuupfid)
 * [Remover Admin](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#del-v1settingentityadminuupfid)
 * [Permissão para Usuário](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#post-v1settingentityaccessuupfid)
 * [Lista Usuários da Entidade](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#get-v1settingentityaccess)
 * [Lista Entidade para Qualquer Usuário](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#get-v1settingentityuser)
 * [Alterar permissão do Usuário](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#patch-v1settingentityaccessuupfid)
 * [Remove Usuário da Entidade](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#del-v1settingentityaccessuupfid)

### Gestores

 * [Adicionar Gestor](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#post-v1settingentitygestores)
 * [Lista os Gestores](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#get-v1settingentitygestores)
 * [Altera um Gestor](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#put-v1settingentitygestoresgestor_id)
 * [Remove um gestor](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#del-v1settingentitygestoresgestor_id)

### Logomarca

 * [Adicionar uma Logomarca](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#post-v1settingentitylogomarca)

### Status

 * [Adiciona um Status de Processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#post-v1settingentitystatus)
 * [Altera um Status](https://github.com/GrupoBRA/Processos-Doc/wiki/Configura%C3%A7%C3%B5es#patch-v1settingentitystatusstatus_id)

# Processos

### Abertura

 * [Abrir Processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processo)
 * [Altera Meta Dados](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#patch-v1processoprocesso_idmeta) 
 * [Altera Status](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#patch-v1processoprocesso_idstatus)
 * [Remove Processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#delete-v1processoprocesso_idremover)

### Listagem

 * [Lista Todos os Processos Paginados](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#get-v1processooffsetlimit)
 * [Lista um Processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#get-v1processoprocesso_id)
 * [Pesquisa Processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processosearchoffsetlimit)

### Documentos do Processo

 * [Vincula Documento em um Processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processoprocesso_iddocumento)
 * [Lista um Documento](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#get-v1documentodocumento_id)
 * [Adiciona uma Revisão de um Documento](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1documentodocumento_idrevisao)
 * [Lista os Dados de uma Revisão](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#get-v1documentodocumento_idrevisaorevisao_id)
 * [Reprocessa um Documento](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1documentodocumento_idreconstruir-auto)
 * [Desvincula Documento de um Processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#delete-v1processoprocesso_iddocumentodocumento_id)
 * [Recria o Vinculo entre Documento e um Processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#head-v1processoprocesso_iddocumentodocumento_id)
 * [Imprimir Documentos](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processoprocesso_iddocumentoimprimir)
 * [Reordena os Documentos](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#patch-v1processoprocesso_iddocumentoreordenar)

### Arquivos

 * [Vincula um Arquivo em um Processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processoprocesso_idarquivo)
 * [Vincula Arquivos em um Processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processoprocesso_idarquivos)
 * [Renomeia um Arquivo](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#patch-v1processoprocesso_idarquivofile_idrenomear)
 * [Desvincula um arquivo de um Processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#delete-v1processoprocesso_idarquivofile_id)
 * [Recria o Vinculo entre um Arquivo e um Processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#get-v1processonumero)

### Numeração

 * [Retorna Próximo Número](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#get-v1processonumero)
 * [Verifica a Disponibilidade de um número](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#head-v1processonumeronumerodisponibilidade)

# Templates

 * [Criar Template](https://github.com/GrupoBRA/Processos-Doc/wiki/Templates#post-v1configuracoestemplate)
 * [Pesquisa Template](https://github.com/GrupoBRA/Processos-Doc/wiki/Templates#get-v1configuracoestemplatesearchneedleoffsetlimit)
 * [Pesquisa Template Default](https://github.com/GrupoBRA/Processos-Doc/wiki/Templates#get-v1configuracoestemplatedefaultsearchneedleoffsetlimit)
 * [Lista um Template](https://github.com/GrupoBRA/Processos-Doc/wiki/Templates#get-v1configuracoestemplatetemplate_id)
 * [Altera um Template](https://github.com/GrupoBRA/Processos-Doc/wiki/Templates#put-v1configuracoestemplatetemplate_id)
 * [Desativa um Template](https://github.com/GrupoBRA/Processos-Doc/wiki/Templates#patch-v1configuracoestemplatetemplate_id)

### Fatores

 * [Inserir Fatores](https://github.com/GrupoBRA/Processos-Doc/wiki/Fatores#post-v1fatores)
 * [Listar Fatores](https://github.com/GrupoBRA/Processos-Doc/wiki/Fatores#get-v1fatores)
 * [Alterar Fatores](https://github.com/GrupoBRA/Processos-Doc/wiki/Fatores#put-v1fatoresid)
 * [Desativar Fator](https://github.com/GrupoBRA/Processos-Doc/wiki/Fatores#patch-v1fatoresfator_id)

### Ofícios

 * [Verifica disponibilidade de número de oficio](https://github.com/GrupoBRA/Processos-Doc/wiki/Of%C3%ADcios#head-v1oficionumeronumerodisponibilidade)

### Portarias

 * [Verifica disponibilidade de número da portaria](https://github.com/GrupoBRA/Processos-Doc/wiki/Portarias#head-v1portarianumeronumerodisponibilidade)

### Benefícios
 * [Benefícios concedidos pela entidade](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#get-v1configuracoesbeneficiostipo)
 * [Criar um novo Benefício](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#post-v1configuracoesbeneficio)
 * [Listar/Pesquisar os benefícios da entidade](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#get-v1configuracoesbeneficiosearchneedleoffsetlimit)
 * [Listar/Pesquisar os benefícios default](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#get-v1configuracoesbeneficiodefaultsearchneedleoffsetlimit)
 * [Clonar um benefício default](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#post-v1configuracoesbeneficioclone)
 * [Listar um benefício](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#get-v1configuracoesbeneficiobeneficio_id)
 * [Alterar informações de um benefício](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#patch-v1configuracoesbeneficiobeneficio_idmeta)
 * [Desativar um benefício](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#patch-v1configuracoesbeneficiobeneficio_id)
 
#### Documentos do benefício
 * [Vincular um documento automático](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#post-v1configuracoesbeneficiobeneficio_iddocs-auto)
 * [Desvincular um documento automático](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#patch-v1configuracoesbeneficiobeneficio_iddocs-autotemplate_id)

#### Regras de aplicabilidade do benefício
 * [Inserir uma regra de aplicabilidade](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#post-v1configuracoesbeneficiobeneficio_idregra)
 * [Editar os dados de uma regra de aplicabilidade](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#patch-v1configuracoesbeneficiobeneficio_idregra)
 * [Remover uma regra de aplicabilidade](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#delete-v1configuracoesbeneficiobeneficio_idregra)

#### Regras de cálculo do benefício
 * [Inserir uma regra de cálculo](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#post-v1configuracoesbeneficiobeneficio_idcalculo)
 * [Editar os dados de uma regra de cálculo](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#patch-v1configuracoesbeneficiobeneficio_idcalculo)
 * [Remover uma regra de cálculo](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#delete-v1configuracoesbeneficiobeneficio_idcalculo)

### Variáveis dos Documentos

 * [Variáveis](https://github.com/GrupoBRA/Processos-Doc/wiki/Vari%C3%A1veis-dos-documentos)

### Roteiro

 * [Roteiro do Processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Roteiro)

### Seções

 * [Listagem das seções](https://github.com/GrupoBRA/Processos-Doc/wiki/Se%C3%A7%C3%B5es)

### Simulação

 * [Simula Regras para um servidor](https://github.com/GrupoBRA/Processos-Doc/wiki/Simul%C3%A7%C3%A3o#regra-espec%C3%ADfica-para-um-servidor)

# CTC
 * [Adicionar ctc](https://github.com/GrupoBRA/Processos-Doc/wiki/CTC#post-v1ctc)
 * [Alterar ctc](https://github.com/GrupoBRA/Processos-Doc/wiki/CTC#put-v1ctcctc_id)
 * [Listar ctc](https://github.com/GrupoBRA/Processos-Doc/wiki/CTC#get-v1ctcctc_id)
 * [Pesquisa ctc](https://github.com/GrupoBRA/Processos-Doc/wiki/CTC#get-v1ctcsearchneedleoffsetlimit)
 * [Desativar ctc](https://github.com/GrupoBRA/Processos-Doc/wiki/CTC#delete-v1ctcctc_id)

# Collections

 * [EntityModel](https://github.com/GrupoBRA/Processos-Doc/wiki/EntityModel)
 * [EntityParamsModel](https://github.com/GrupoBRA/Processos-Doc/wiki/EntityParams)
 * [TemplateModel](https://github.com/GrupoBRA/Processos-Doc/wiki/TemplateModel)
 * [DocumentoModel](https://github.com/GrupoBRA/Processos-Doc/wiki/DocumentoModel)
 * [BeneficioModel](https://github.com/GrupoBRA/Processos-Doc/wiki/BeneficioModel)
 * [FatoresModel](https://github.com/GrupoBRA/Processos-Doc/wiki/FatoresModel) 
 * [ProcessoModel](https://github.com/GrupoBRA/Processos-Doc/wiki/ProcessoModel)
 * [SeguradoDataModel](https://github.com/GrupoBRA/Processos-Doc/wiki/SeguradoDataModel)
 * [NextNumberModel](https://github.com/GrupoBRA/Processos-Doc/wiki/NextNumberModel)
 * [CTCModel](https://github.com/GrupoBRA/Processos-Doc/wiki/CTCModel)
 * [CidModel](https://github.com/GrupoBRA/Processos-Doc/wiki/CidModel)
 * [CTCParamsModel](https://github.com/GrupoBRA/Processos-Doc/wiki/CTCParams)
 * [WorkflowModel](https://github.com/GrupoBRA/Processos-Doc/wiki/WorkflowModel)

# Parametrização de uma nova entidade

 * [Entidade](https://github.com/GrupoBRA/Processos-Doc/wiki/Parametriza%C3%A7%C3%A3o-de-uma-entidade#entidade)
 * [Usuários](https://github.com/GrupoBRA/Processos-Doc/wiki/Parametriza%C3%A7%C3%A3o-de-uma-entidade#usu%C3%A1rios)
 * [Processos](https://github.com/GrupoBRA/Processos-Doc/wiki/Parametriza%C3%A7%C3%A3o-de-uma-entidade#processos)
 * [RH](https://github.com/GrupoBRA/Processos-Doc/wiki/Parametriza%C3%A7%C3%A3o-de-uma-entidade#rh)

# Workflow

 * [Workflow(Descrição)](https://github.com/GrupoBRA/Processos-Doc/wiki/WorkFlow-do-processo)
 * [Workflow](https://github.com/GrupoBRA/Processos-Doc/wiki/WorkFlow)