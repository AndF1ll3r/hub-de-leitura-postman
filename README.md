# Hub de Leitura — Testes do Catálogo no Postman

Exercício de testes funcionais da API do Hub de Leitura. A coleção verifica listagem, filtro por categoria e o ciclo de cadastro, consulta, alteração e exclusão de um livro de teste.

## Como executar

1. Baixe a [API do Hub de Leitura](https://github.com/EBAC-QE/hub-de-leitura-api), rode `npm install` e depois `npm start` na pasta da API. Mantenha o servidor ativo. Consulte o [Swagger local](http://localhost:3000/api-docs).
2. No Postman, use **Import** para abrir [Catalogo-de-Livros.postman_collection.json](Catalogo-de-Livros.postman_collection.json).
3. Nas variáveis da coleção, confira `baseUrl` (padrão `http://localhost:3000/api`) e preencha localmente `adminEmail` e `adminPassword` com a conta administrativa de teste documentada no README da API. A coleção foi validada com o catálogo inicial da API, que inclui livros da categoria Fantasia.
4. Use **Run collection** para executar os itens na ordem, começando pelo login. O token e o ID do livro são reaproveitados durante a execução. O livro tem um título único e é removido no final.

## Cenários

| Método | Cenário | Resultado |
| --- | --- | --- |
| POST | Autenticar a conta administrativa de teste | 200, perfil de administrador e token |
| GET | Listar o catálogo com limite de dois itens | 200, dois livros e limite confirmado na paginação |
| GET | Filtrar pela categoria Fantasia | 200, lista com livros da categoria solicitada |
| GET | Consultar com ID inválido | 400, mensagem de ID inválido |
| POST | Tentar cadastrar sem título | 400, erro associado ao campo `title` |
| POST | Cadastrar livro temporário | 201, ID e dados enviados |
| GET | Consultar o livro criado | 200, ID, título e categoria esperados |
| PUT | Alterar o título do livro | 200, ID e campo atualizado |
| GET | Verificar a atualização gravada | 200, título atualizado |
| DELETE | Remover o livro temporário | 200, ID e título do livro removido |
| GET | Consultar o ID depois da exclusão | 404, livro não encontrado |

## Validação

Coleção executada com Newman, o executor de coleções do Postman, contra a API local da EBAC no commit `720eb21`. Duas iterações consecutivas concluíram **22 requisições e 44 asserções sem falhas**.
