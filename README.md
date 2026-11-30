# Exo.WebApi – Atividade 3

API REST em C#/.NET 6 com Entity Framework Core para a ExoApi (UC Desenvolvimento de APIs – SENAI).

Esta etapa implementa a estrutura da API (Context, Model, Repository e Controller) e o método **GET** que lista os projetos cadastrados no banco SQL Server.

## Estrutura

| Pasta | Classe | Função |
|---|---|---|
| Contexts | ExoContext.cs | Conexão com o banco de dados |
| Models | Projeto.cs | Entidade Projeto (Id, NomeDoProjeto, Area, Status) |
| Repositories | ProjetoRepository.cs | Acesso aos dados (método Listar) |
| Controllers | ProjetosController.cs | Endpoint `GET api/projetos` |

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

## Resultado esperado

```json
[{"id":1,"nomeDoProjeto":"Projeto A - Obras BR","area":"Construção Civil","status":true},
 {"id":2,"nomeDoProjeto":"Projeto B - SENAI Fest","area":"Eventos","status":false},
 {"id":3,"nomeDoProjeto":"Projeto C - Hackathon Fest","area":"Eventos","status":true}]
```
