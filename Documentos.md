# Documentos

### POST /v1/documento/

- Verificar se o usuário possui permissão para acessar este recurso ou retornar status-code 401
- Validar o input ou retornar status-code 406
-   Inserir os dados na collection  [documento](https://github.com/GrupoBRA/Processos-Doc/wiki/DocumentoModel)

Header: 
> Authorizarion: Bearer {JWT}
> Content-type: {SHA1-Payload}

Resposta:
```Javascript
{
  "tipo": "auto|input", // string(30)
  "template_id": "{snowflake_id}|null", // string(30) ou null
  "titulo": "Declaração de não acúmulo de cargos", // string(100)
  "content": "" // Texto completo podendo conter HTML/CSS
}
```
Resposta:

> 201 | 401 | 403 | 404 