

# Permissões

 - As permissões serão controladas pelos status, de modo que cada status criado nas configurações da entidade será um nível de permissão, na section 'workflow' a ser salva no array 'access' do EntityModel, conforme o exemplo:

```Javascript
	{
	  "id": "workflow",
	  "access_level": [
	    {
	      "value": "{3-byte-hex}",
	      ...
	    }
	  ]
	}
```
Obs.: O nível de permissão de cada status será definido pela ordem na qual ele foi cadastrado, de modo que, o status cadastro por último possui o nível mais alto de permissão. Isto só aplica para usuários que **NÃO POSSUEM** permissão de administrador da entidade.


O workflow de cada entidade será definido no WorkflowModel.


## Abertura
 - Ao abrir o processo, se a entidade optou pela aplicação de um workflow de processo específico, ao compilar cada documento do BenefícioModel a partiri de seus respectivos templates, este só poderá ser adicionado ao ProcessoModel, se e somente se o seu respectivo template_id constar no WorkflowModel sob o id do status de abertura da Entidade.


## Atualização de Status

 - Ao atualizar o status de um processo, se a entidade optou pela aplicação de um workflow de processo específico, as seguintes ações devem ser tomadas
     * Antes de atualizar o ProcessoModel com o novo status, o sistema deve verificar a permissão deste usuário na entidade, conforme descrito na seção "Permissões";
     * Verificar se o status para o qual o ProcessoModel vai ser transitado, é o imediatamente posterior ao atual, consultando a lista dos status da entidade no EntityModel.
     * Após a atualização do ProcessoModel no passo anterior, o serviço de reprocessamento deve executado afim de que os documentos vínculados ao novo status sejam compilados a partir de seus respectivos templates e adicionados no array "documentos" o ProcessoModel;
     *  Ao compilar cada documento do BenefícioModel a partir de seus respectivos templates, este só poderá ser adicionado ao ProcessoModel, se e somente se o seu respectivo template_id constar no WorkflowModel sob o id do status de abertura da Entidade;




# WorkflowModel

```Javascript
{
  "oid": "3a95c3e244e390e7ca8ced6d3abc0b",
  "oeid": "3a95c3e244e390e7ca8ced6d3aXXXX",
  "uupfid": "66eda041f016cc30f4987170ff0f9d",
  "data_hora": "2018-03-30T00:00:00.000Z",
  "workflow": [
    {
      "status_id": "{3-bytes-hex}",
      "templates": [
        "{snowflake-id}",
        "{snowflake-id}"
      ],
      "uupfid": "{snowflake_id}",
      "data_hora": "2018-03-30T00:00:00.000Z"
    }
  ],
  "status": [
    {
      "active": true,
      "uupfid": "{snow-flake-id}",
      "data_hora": "{%Y-%m-%d %H:%M:%S}"
    }
  ]
}
```
