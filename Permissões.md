## Verificar permissão do usuário

1. Em posse das chaves "oid", "oeid", "uupfid", "section_id" e "level", verificar se o uupfid consta como administrador **ativo**, do documento correspondente às chaves "oid" e "oeid" do usuário na collection "entity";

   * _Caso seja, retornar true_;

2. Verificar no array access do documento localizado no passo 1, se existe um objeto correspondente ao uupfid informado e neste objeto uma chave correspondente à "section_id" em análise, caso exista, verificar se o usuário possui registro ativo 
com "level" igual ou superior ao level exigido;
   
   * _Caso possua, retornar true_;

3. Caso nenhuma das condições anteriores seja satisfeita;

   * _Retornar false_;