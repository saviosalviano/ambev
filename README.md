# Ambev Developer Evaluation

API REST desenvolvida em .NET 8 para avaliação de desenvolvedores da Ambev, seguindo princípios de Clean Architecture e Domain-Driven Design.

## 🏗️ Arquitetura

O projeto segue **Clean Architecture** com **DDD** organizado em camadas:

- **Domain**: Entidades, enums, validações e regras de negócio
- **Application**: Casos de uso (CQRS), handlers e validadores
- **Infrastructure (ORM)**: Repositórios, contexto EF Core e migrações
- **WebApi**: Controllers, middleware e configurações
- **Common**: Funcionalidades transversais (segurança, logging, validação)
- **IoC**: Injeção de dependência

## 🚀 Tecnologias

- **.NET 8** com ASP.NET Core
- **Entity Framework Core** com PostgreSQL
- **MediatR** para CQRS
- **AutoMapper** para mapeamento
- **JWT** para autenticação
- **BCrypt** para hash de senhas
- **FluentValidation** para validação
- **Serilog** para logging
- **Docker** com Docker Compose
- **Swagger** para documentação da API

## 📋 Funcionalidades

### Gestão de Usuários
- ✅ Criação de usuários
- ✅ Consulta de usuários
- ✅ Exclusão de usuários
- ✅ Autenticação JWT
- ✅ Validação robusta (email, telefone, senha)
- ✅ Estados: Active, Inactive, Suspended

## 🐳 Docker

O projeto inclui Docker Compose com os seguintes serviços:

- **API**: Aplicação .NET 8 (porta 8080/8081)
- **PostgreSQL**: Banco de dados principal (porta 5432)
- **MongoDB**: Banco NoSQL (porta 27017)
- **Redis**: Cache (porta 6379)

### Executar com Docker

```bash
docker-compose up -d
```

## 🛠️ Desenvolvimento

### Pré-requisitos

- .NET 8 SDK
- Docker Desktop
- PostgreSQL (se não usar Docker)

### Executar localmente

1. Clone o repositório
2. Configure a connection string no `appsettings.json`
3. Execute as migrações:
   ```bash
   dotnet ef database update --project src/Ambev.DeveloperEvaluation.ORM
   ```
4. Execute a aplicação:
   ```bash
   dotnet run --project src/Ambev.DeveloperEvaluation.WebApi
   ```

### Testes

```bash
# Executar todos os testes
dotnet test

# Executar testes unitários
dotnet test tests/Ambev.DeveloperEvaluation.Unit

# Gerar relatório de cobertura
./coverage-report.bat  # Windows
./coverage-report.sh   # Linux/Mac
```

## 📚 Documentação da API

Após executar a aplicação, acesse:
- Swagger UI: `https://localhost:8081/swagger`
- Health Check: `https://localhost:8081/health`

## 🔐 Autenticação

A API utiliza JWT Bearer Token. Para autenticar:

1. Faça POST para `/api/auth/authenticate` com credenciais válidas
2. Use o token retornado no header: `Authorization: Bearer {token}`

## 📁 Estrutura do Projeto

```
src/
├── Ambev.DeveloperEvaluation.Domain/     # Entidades e regras de negócio
├── Ambev.DeveloperEvaluation.Application/ # Casos de uso e handlers
├── Ambev.DeveloperEvaluation.ORM/         # Repositórios e contexto EF
├── Ambev.DeveloperEvaluation.WebApi/      # Controllers e configurações
├── Ambev.DeveloperEvaluation.Common/      # Funcionalidades compartilhadas
└── Ambev.DeveloperEvaluation.IoC/         # Injeção de dependência

tests/
├── Ambev.DeveloperEvaluation.Unit/        # Testes unitários
├── Ambev.DeveloperEvaluation.Integration/ # Testes de integração
└── Ambev.DeveloperEvaluation.Functional/  # Testes funcionais
```

## 🤝 Contribuição

1. Faça fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto é propriedade da Ambev e destinado para fins de avaliação técnica.