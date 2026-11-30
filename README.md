# Exo.WebApi

API REST em C#/.NET 6 com Entity Framework Core para a ExoApi (UC Desenvolvimento de APIs – SENAI).

## Progresso

| Atividade | Entrega |
|---|---|
| 3 | Estrutura da API (Context, Model, Repository, Controller) e `GET` de projetos, testado no navegador |
| 4 | Restante do CRUD de projetos (`POST`, `GET {id}`, `PUT`, `DELETE`), testado no Insomnia |
| 5 | CRUD de usuários (model, repository, controller, `DbSet` e injeção de dependência), testado no Insomnia |

## Endpoints

| Método | Rota | Descrição | Retorno |
|---|---|---|---|
| GET | `/api/projetos` | Lista todos os projetos | 200 OK |
| GET | `/api/projetos/{id}` | Busca um projeto pelo id | 200 OK / 404 Not Found |
| POST | `/api/projetos` | Cadastra um projeto | 201 Created |
| PUT | `/api/projetos/{id}` | Atualiza um projeto | 204 No Content |
| DELETE | `/api/projetos/{id}` | Remove um projeto | 204 No Content / 400 Bad Request |
| GET | `/api/usuarios` | Lista todos os usuários | 200 OK |
| GET | `/api/usuarios/{id}` | Busca um usuário pelo id | 200 OK / 404 Not Found |
| POST | `/api/usuarios` | Cadastra um usuário | 201 Created |
| PUT | `/api/usuarios/{id}` | Atualiza um usuário | 204 No Content |
| DELETE | `/api/usuarios/{id}` | Remove um usuário | 204 No Content / 400 Bad Request |

## Estrutura

| Pasta | Classe | Função |
|---|---|---|
| Contexts | ExoContext.cs | Conexão com o banco de dados |
| Models | Projeto.cs | Entidade Projeto (Id, NomeDoProjeto, Area, Status) |
| Models | Usuario.cs | Entidade Usuario (Id, Email, Senha) |
| Repositories | ProjetoRepository.cs | Acesso aos dados (Listar, Cadastrar, BuscarporId, Atualizar, Deletar) |
| Repositories | UsuarioRepository.cs | Acesso aos dados (Login, Listar, Cadastrar, BuscaPorId, Atualizar, Deletar) |
| Controllers | ProjetosController.cs | Endpoints REST de `api/projetos` |
| Controllers | UsuariosController.cs | Endpoints REST de `api/usuarios` |

## Como executar

1. Execute o script `cria-db.sql` no SSMS para criar o banco `ExoApi`.
2. Ajuste a string de conexão em `Contexts/ExoContext.cs` conforme sua instalação do SQL Server.
3. No terminal, dentro da pasta do projeto:

```bash
dotnet restore
dotnet build
dotnet run
```

4. Acesse no navegador: `https://localhost:7154/api/projetos`

## Testes no Insomnia

Importe `insomnia/ExoApi-Insomnia.json` no Insomnia (**Import → From File**). A coleção traz duas pastas com as requisições na ordem dos roteiros:

- **Projetos:** listar, cadastrar o Projeto D, buscar, atualizar e deletar o id 4.
- **Usuarios:** listar, cadastrar `email_tres@sp.br`, buscar, atualizar e deletar o id 3.

Exemplo de corpo para `POST`:

```json
{
  "nomeDoProjeto": "Projeto D - Senai FIT",
  "area": "Saúde",
  "status": true
}
```

## Resultado esperado do GET

```json
[{"id":1,"nomeDoProjeto":"Projeto A - Obras BR","area":"Construção Civil","status":true},
 {"id":2,"nomeDoProjeto":"Projeto B - SENAI Fest","area":"Eventos","status":false},
 {"id":3,"nomeDoProjeto":"Projeto C - Hackathon Fest","area":"Eventos","status":true}]
```
