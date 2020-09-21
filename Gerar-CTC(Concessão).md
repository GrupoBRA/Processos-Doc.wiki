# Gerar CTC para concessão de benefício

1. Coletar todos os tempos averbados do servidor na SocialAPI através do end-point [exchange](https://github.com/GrupoBRA/SocialAPI-v2-Doc/wiki/Exchange).
2. Coletar o período de contribuição do servidor  deste à sua admissão no cargo atual até a data de emissão da CTC, através [deste end-point](https://github.com/GrupoBRA/Rh-Doc/wiki/Servidor#get-v1servidorservidor_id)
3. Gerar um número para a CTC automaticamente consultando os já emitidos para esta entidade.
4. Consultar a collection [EntityParams](https://github.com/GrupoBRA/Processos-Doc/wiki/EntityParams) para preencher os seguintes campos:
   * orgao_destinatario 
   * fonte_informacao
   * depto_responsavel
   * depto_nome_responsavel
   * orgao_responsavel
   * orgao_nome_responsavel
   * ug_nome_responsavel
5. Salvar os dados desta CTC na collection [CTCModel](https://github.com/GrupoBRA/Processos-Doc/wiki/CTCModel)
6. Gerar a CTC em PDF conforme o [este modelo](https://github.com/GrupoBRA/ProcessosAPI/files/5243056/Mat_0005233_certidao_tempo_contribuicao_17-09-2020-23_46_17.pdf)

Modelo com as variáveis anotadas: [CTC Anotada](https://github.com/GrupoBRA/ProcessosAPI/files/5258300/Mat_0005233_certidao_tempo_contribuicao_17-09-2020-23_46_17.1.pdf)


# Reprocessar CTC já emitida para concessão de benefício
1. Refazer os passos de 1 a 4 descritos no procedimento "Gerar CTC para concessão de benefício".
2. Atualizar o documento já existente na collection [CTCModel](https://github.com/GrupoBRA/Processos-Doc/wiki/CTCModel) com os novos dados coletados.
6. Gerar a CTC em PDF conforme o [este modelo](https://github.com/GrupoBRA/ProcessosAPI/files/5243056/Mat_0005233_certidao_tempo_contribuicao_17-09-2020-23_46_17.pdf)
