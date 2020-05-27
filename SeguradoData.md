### GET /v1/segurado-data/{pf_id}/servidor/{servidor_id}/processo/{processo_id}/
Verifica se há informações novas no cadastro social e de servidor

- Executar as requisições necessárias para carregamento do [SeguradoDataModel](https://github.com/GrupoBRA/Processos-Doc/wiki/SeguradoDataModel), calcular o checksum do retorno atualizado considerando apenas os dados que _**NÃO PODEM**_ ser atualizados e comparar com o último salvo no model
- Caso não existam diferenças, retornar status-code 404
- Caso existam, retonar apenas o status-code 200, sem body

Header: 
> Authorizarion: Bearer {JWT}

Status-codes:
> 200 | 401 | 403 | 404
