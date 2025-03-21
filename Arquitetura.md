# Arquitetura do QueroPlaces

## Visão Geral da Arquitetura

O QueroPlaces utiliza uma arquitetura limpa e modular, seguindo os princípios de Clean Architecture e CQRS (Command Query Responsibility Segregation).

## Camadas da Aplicação

### Apresentação (API)
- **Responsabilidade**: Exposição de endpoints
- **Tecnologia**: ASP.NET Core Controllers
- **Características**:
  - Validação de entrada
  - Tratamento de exceções
  - Documentação Swagger

### Aplicação
- **Responsabilidade**: Lógica de negócio
- **Tecnologia**: MediatR (CQRS)
- **Componentes**:
  - Queries
  - Commands
  - Handlers
  - Validators (FluentValidation)

### Domínio
- **Responsabilidade**: Regras de negócio核
- **Componentes**:
  - Entidades
  - Objetos de Valor
  - Eventos de Domínio
  - Exceções de Domínio

### Infraestrutura
- **Responsabilidade**: Implementações técnicas
- **Componentes**:
  - Persistência (Entity Framework Core)
  - Repositórios
  - Serviços externos
  - Integração com Redis, Elasticsearch

## Padrões Arquiteturais

- **Injeção de Dependência**
- **Repository Pattern**
- **Unit of Work**
- **Mediator Pattern**
- **Specification Pattern**

## Fluxo de Requisição

1. Requisição chega no Controller
2. MediatR direciona para Query/Command Handler
3. Validação (FluentValidation)
4. Execução da lógica de negócio
5. Acesso a dados via Repositórios
6. Resposta retornada ao cliente

## Princípios SOLID

- **S**ingle Responsibility
- **O**pen/Closed
- **L**iskov Substitution
- **I**nterface Segregation
- **D**ependency Inversion

## Considerações de Segurança

- Validação de entrada
- Tratamento de exceções
- Logging de operações
- Cache seguro
- Prevenção de injeção de SQL