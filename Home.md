# Processos

### Introdução
Foi solicitado a criação de uma aplicação para gestão de processos eletrônicos de concessão de aposentadorias e pensões. 

### Objetivo
A aplicação deve permitir ao usuário criar um processo vinculado a um CPF e uma matrícula de um servidor, doravante denominado interessado, criar, editar e fazer uploads de arquivos e documentos que se fizerem necessários à construção de tal processo. A aplicação deve gerar uma conjunto finito de documentos pré-estruturados, com os dados do interessado inseridos automaticamente e além disso fazer um controle do fluxo do processo entre as fases de tramitação possíveis.

### Tipos de processso

Os processos suportados pela aplicação se dividem em dois tipos: Aposentadoria e Pensão. As definições de cada tipo de processo estão disponíveis no link abaixo.

   * [Definições de processos](https://github.com/GrupoBRA/Processos-Doc/wiki/Defini%C3%A7%C3%B5es-de-processos)

# Especificações:

### Documentos do sistema

Todos os documentos automatizados devem ser criados com base em seus respectivos layouts, utilizando os dados do interessado e da entidade concessora. Todos os documentos deste tipo devem prover ao usuário a possibilidade de em qualquer uma das 3(três) primeiras fases do processo, serem gerados novamente, utilizando os dados atualizados do interessado e da entidade, se houverem. A lista completa com os documentos automatizados suportados pela aplicação e as suas respectivas definições, pode ser encontrada no link abaixo. 

   * [Definições de documentos](https://github.com/GrupoBRA/Processos-Doc/wiki/Defini%C3%A7%C3%B5es-de-documentos)

### Documentos do usuário

O usuário deve ter a possibilidade de editar todos os documentos gerados pelo sistema, criar novos documentos de texto e fazer upload de outros documentos, dos tipos: texto(doc/odf/rtf/txt), planilha, PDF e imagem(todos os formatos conhecidos).

### Versionamento de documentos

Todos os documentos devem manter um histórico de versionamento, com todas as revisões criadas pelo usuário sempre que um documento é salvo com alterações.

### Editor de documentos in-app

A aplicação deve prover um editor de texto completo afim de permitir ao usuário a criação e edição de documentos de textos sem a necessidade de instalação de qualquer programa editor de documentos, como ***Word***, ***Libre Office*** etc. Este editor também estará disponível para edição dos documentos gerados pelo sistema.

### Download em PDF

O usuário deve ter a possibilidade de fazer o download em único arquivo de PDF do processo completo ou apenas de peças selecionados por ele, na mesma ordem em que são visualizadas em tela.


### Configurações da entidade

O usuário por conta própria deve ter a possibilidade de cadastrar e atualizar todos os parâmetros necessários de cada entidade para a gestão dos seus processos. Caso a entidade não possua as suas próprias configurações para um ou mais parâmetros, ela deve herdar os parâmetros da entidade padrão(Grupo BRA), afim de se evitar a reinputação de dados idênticos, como fatores de atualização monetária, por exemplo. O detalhamento dos parâmetros suportados pela aplicação pode ser acessado no link abaixo.

   * [Definições de parâmetros da entidade](https://github.com/GrupoBRA/Processos-Doc/wiki/Par%C3%A2metros-da-entidade)


# Fases do processo

O processo possui 6(seis) fases de tramitação: abertura, deferimento e envio ao Tribunal de Contas do Estado(TCE), indeferido, improcedente e Homologado. O processo é aberto e os documentos automatizados são criados, a partir daí o usuário pode adicionar novos documentos via upload ou via editor de texto da aplicação, imprimir o processo completo, reorganizar/remover os documentos do processo e tramitá-lo para as próximas fases.

### Abertura do processo

Para abrir um processo, o CPF e a matrícula de um servidor devem ser informados. Apenas um processo de cada tipo pode vinculado uma combinação CPF-Matrícula, de modo que uma matrícula pode conter um processo de aposentadoria e um de pensão, mas nunca 2(dois) do mesmo tipo, processos registrados como ***improcendentes*** não interferem nesta regra. O usuário deverá informar a ***regra de [aposentadoria](https://github.com/GrupoBRA/Processos-Doc/wiki/Par%C3%A2metros-da-entidade#regras-de-aposentadoria) ou [pensão](https://github.com/GrupoBRA/Processos-Doc/wiki/Par%C3%A2metros-da-entidade#regras-de-pens%C3%A3o)*** na qual o processo de concessão se baseará dentre as regras determinadas pela lei municipal em vigor ou pela Constituição, caso o município ainda não tenha legislado. Em seguida um número de processo deve ser criado, de acordo com a configuração de numeração de processos da entidade em uso, também deve ser possível o usuário informar um número manualmente, desde que o número informado não esteja em uso por outro processo em tramitação.


### Deferimento do processo

Após a abertura do processo, este já está imediatamente apto a ser deferido, cabendo ao usuário a verificação dos documentos do processo, bem como adições e/ou alterações que se fizerem necessárias para a concessão. Ao realizar o deferimento, um número de portaria deve ser criado, de acordo com a configuração de numeração de portarias da entidade em uso, também deve ser possível o usuário ***informar um número manualmente***, desde que o número informado não esteja em uso por outro processo em tramitação. O documento automático do tipo "poraria" deve ser atualizado para constar este número e a data da portaria, que também pode ser ***informada*** pelo usuário.

### Envio para o TCE

Após a análise final de todos os documentos criados/editados pelo sistema e pelo usuário no processo, este já pode ser encaminhado ao TCE para homologação. Ao realizar o envio, um número de ofício deve ser criado, de acordo com a configuração de numeração de ofícios da entidade em uso, também deve ser possível o usuário ***informar um número manualmente***, desde que o número informado não esteja em uso por outro processo em tramitação. O documento automático do tipo "Ofício de encaminhamento ao TCE" deve ser atualizado para constar este número e a data do ofício, que também pode ser ***informada*** pelo usuário. Nesta fase as alterações no processo são bloqueadas e apenas o documento do tipo "homologação" pode ser adicionado/editado.

### Indeferido

Caso o processo seja indeferido pelo TCE por questões técnicas que podem ser corrigidas e permitam que o processo seja corrigido e submetido novamente para homologação. Nesta fase o processo é reabero para adição, alteração e remoção de documentos novamente, afim de sanar a irregularidade ténica apontada pelo TCE como causa do indeferimento.

### Improcedente

Caso o processo seja considerado improcedente pelo TCE, de modo que não hajam correções a serem aplicadas para que o processo seja enviado novamente para homoloção. Nesta fase nenhuma alteração ou remoção no processo é permitida apenas o documento do tipo "declaração de improcedência" pode ser adicionado/editado, o processo constará arquivado _ad eternum_, disponível apenas para futuras consultas.


### Homologado

Após o envio para o TCE e a sua homologação, o processo está concluído e deve ser tramitado para a fase homologado. Após isso, nenhuma alteração ou remoção no processo é permitida, ele constará arquivado _ad eternum_, disponível apenas para futuras consultas.

