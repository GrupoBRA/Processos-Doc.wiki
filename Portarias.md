## Numeração das Portarias

### HEAD /v1/portaria/numero/{numero}/disponibilidade/
Verifica se um número de portaria informado manualmente pelo usuário está disponível para utilização.

- Verificar se o usuário possui permissão para acessar este recurso, senão retornar status-code 401
- Verificar na collection (a definir) se existe um registro ativo utilizando a numeração informada, caso exista retornar 409
- Retornar apenas status-code 200, sem conteúdo.

Header: 
> Authorizarion: Bearer {JWT}

Resposta:
(empty)

Resposta:

> 200 | 401 | 403 | 404 | 409