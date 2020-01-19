
# Roteiro do processo

## Listagem da Grid

1. Na tela inicial da aplicação, exibir uma Grid carregando os dados a partir do [end-point](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#get-v1processooffsetlimit).
   * Caso não haja nenhum, exibir uma imagem/ícone no lugar da Grid, denotando a ausência de registros a serem exibidos.

 2. Os valores para o campo "***Status***" devem ser recuperados da variável ***$store***, onde estão as configurações da entidade.

3. Os valores para o campo "***Tipo de benefício***" devem ser recuperados do [end-point](https://github.com/GrupoBRA/Processos-Doc/wiki/Benef%C3%ADcios#get-v1configura%C3%A7%C3%B5esbenef%C3%ADciostipo), que irá retornar a lista de benefícios configurados para concessão pela entidade.


## Filtragem da grid

Acima da grid, devem ser exibidos os seguintes controles:
1. Filtros
2. Imprimir
3. Exportar XLS
4. Buscar

Suas ações são as seguintes:

1. Deve exibir os campos disponíveis para busca e sempre que algum deles tiver seu valor alterado, submter uma requisição para o [end-point](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processosearchoffsetlimit) e listar os resultados retornados ou exibir a frase "Nenhum resultado encontrado..." logo abaixo dos headers da grid. Os campos para busca são:
   * Número do processo
   * Status do processo
   * Intervalo de data de abertura do processo(Abertos entre data1 e data2)
   * Tipo de processo(aposentadoria/pensão)
   * Benefício(Regras de aposentadoria/pensão)
  
2. Botão para impressão dos processos listados na Grid com ou sem filtro

3. Botão para exportação em XLS dos processos listados na Grid com ou sem filtro

4. Botão para habiliar o campo de busca por texto entro os registros já listados na Grid.

## Abertura

1. Ao abrir um processo, assim que o usuário informar os dados de interessado(pf_id + servidor_id), tipo(aposentadoria/pensão), benefício(Regras) e a data de abertura do processo, o client deve enviar uma requisição para o [end-point](https://github.com/GrupoBRA/Processos-Doc/wiki/Simul%C3%A7%C3%A3o#post-v1simuladorbeneficio_id) utilizando a data do processo como data da simulação, verificar o resultado da simulação  e prosseguir da seguinte forma 

   * Se for ***false***, exibir uma mensagem dizendo que o servidor informado não atende aos requisitos de elegibilidade para o benefício selecionado, e um botão para download do relatório da simulação, que será retornado pelo end-point.
   * Se for ***true***, seguir para o passo 2.

2. Enviar uma requisiçã o para o este [end-ponint](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#get-v1processonumero) e preencher o campo número do processo  com o valor retornado. Caso o usuário deseje, ele poderá informar manualmente um número de processo diferente, porém a disponibilidade desse número deve ser verificada pelo [end-point](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#head-v1processonumeronumerodisponibilidade).
    * Se o status-code retornado for 409, o botão de envio do processo deve ser desativado e uma mensagem sobre a indisponibildiade do número deve ser exibida ao usuário.
    * Se o retorno for 200, o usuário pode prosseguir.
3. Qaundo o usuário clicar no botão de envio, enviar uma requisição para o [end-pont](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processo) e avaliar o retorno:
   * Caso seja diferente de 201, exibir um ***toast*** com a mensagem "Não foi possível atender a sua solicitação no momento...tente novamente em instantes."
   * Caso seja 200, seguir para o próximo tópico.

## Listagem de um processo em andamento

1. Ao carregar  página de um processo, listar os dados pela sua id através do [end-point](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#get-v1processoprocesso_id). 

2. A exibição do processo para manuseio, se dará em 2(duas) abas, uma denominada "[Documentos do Processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Roteiro#documentos-do-processo)" e outra "[Dados do Processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Roteiro#dados-do-processo)"

4. Caso o status atual do processo seja um dos citados abaixo, todas as operações de alteração do processo, seus documentos e arquivos, com exceção do status, devem ser desabilitadas e o processo deve assumir um comportamento ***read-only***:
   * ENVIADO_TCE
   * IMPROCEDENTE_TCE
   * HOMOLOGADO_TCE


### Documentos do processo

- Deve exibir ícones de ação em massa sobre todos documentos: 
	   * [Imprimir](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processoprocesso_iddocumentoimprimir)

- Deve exibir um botão para criação de um novo [documento](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processoprocesso_iddocumento)

- Deve exibir um seletor para [tramitação](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#patch-v1processoprocesso_idstatus) do processo entre as fases possíveis.

- Deve exibir uma grid com todos os documentos e arquivos do processo com ***status ativo***, seguindo o parâmetro "ordem" de cada documento/arquivo, sendo que os documentos com valores menores devem ser exibidos no topo. Cada documento deve permitir as seguintes ações individuais:
    * [Reordenar](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#patch-v1processoprocesso_iddocumentoreordenar)
    * [Reprocessar](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processoprocesso_iddocumentodocumento_idreconstruir-auto), quando for do tipo "auto"
    * [Imprimir](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processoprocesso_iddocumentoimprimir)
    * [Alterar](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processoprocesso_iddocumentodocumento_idrevision)
    * [Renomear](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#patch-v1processoprocesso_idarquivofile_idrenomear), quando for um arquivo
    * [Deletar](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#delete-v1processoprocesso_idarquivofile_id)

### Dados do processo

- Deve exibir um formulário com campos para [alteração dos parâmetros de um processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#patch-v1processoprocesso_idmeta):

- Data de abertura do processo
- Data da portaria
- Data da concessão
- incapacidade_em_atividade(apenas quando se tratar de processo de aposentadoria por incapacidade, geral ou transição)

## Ações de um processo
Com o processo já aberto as ações possíveis são as seguintes:

-  [Atualizar  processo](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#patch-v1processoprocesso_idmeta)
- [Adicionar documentos](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processoprocesso_iddocumento)
- [Revisar documentos](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processoprocesso_iddocumentodocumento_idrevision)
- [Reprocessar documentos automaticos](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processoprocesso_iddocumentodocumento_idreconstruir-auto)
- [Deletar documentos](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#delete-v1processoprocesso_iddocumentodocumento_id)
- [Restaurar documentos deletados](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#head-v1processoprocesso_iddocumentodocumento_id)
- [Adicionar arquivos](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#post-v1processoprocesso_idarquivo)
- [Renomear arquivos](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#patch-v1processoprocesso_idarquivofile_idrenomear)
- [Deletar arquivos](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#delete-v1processoprocesso_idarquivofile_id)
- [Restaurar arquivos deletados](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#head-v1processoprocesso_idarquivofile_id)
- [Tramita](https://github.com/GrupoBRA/Processos-Doc/wiki/Processo#patch-v1processoprocesso_idstatus) o processo entre os estados possíveis
