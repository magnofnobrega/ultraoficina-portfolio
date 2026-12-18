# UltraOficina — Backend

**Sistema de gestão para oficinas mecânicas | Projeto de portfólio**

O UltraOficina é um sistema backend desenvolvido para apoiar a gestão de oficinas mecânicas, com foco em organização, segurança, controle de acesso e isolamento de dados entre empresas.

O projeto está sendo desenvolvido com Java e Spring Boot, utilizando uma arquitetura em camadas e uma API REST.

## Tecnologias utilizadas

- Java 21
- Spring Boot
- Spring Data JPA / Hibernate
- Spring Security
- JWT
- PostgreSQL
- Flyway
- Maven
- JUnit 5
- Mockito
- MockMvc
- Swagger / OpenAPI

## Funcionalidades implementadas

- Cadastro e gerenciamento de oficinas.
- Autenticação e geração de tokens JWT.
- Gerenciamento de usuários e perfis de acesso.
- Cadastro e gerenciamento de clientes.
- Cadastro e gerenciamento de veículos.
- Cadastro e gerenciamento de serviços.
- Operações com paginação.
- Validação de dados e regras de negócio.
- Ativação e desativação de registros.

## Documentação da API — Swagger

A API REST possui documentação interativa baseada em OpenAPI 3.1, organizada por módulos de negócio.

### Visão geral

![Visão geral da API](imagens/swagger-visao-geral.png)

### Clientes

![Endpoints de clientes](imagens/swagger-clientes.png)

### Oficinas

![Endpoints de oficinas](imagens/swagger-oficinas.png)

### Serviços

![Endpoints de serviços](imagens/swagger-servicos.png)

### Usuários

![Endpoints de usuários](imagens/swagger-usuarios.png)

### Veículos

![Endpoints de veículos](imagens/swagger-veiculo.png)

## Arquitetura e segurança

O backend utiliza separação de responsabilidades entre Controllers, Services, Repositories, Entities e DTOs.

A segurança é implementada com Spring Security e JWT, com os seguintes perfis:

- SUPER_ADMIN
- ADMIN
- GERENTE
- FUNCIONARIO

O sistema utiliza isolamento multiempresa (*multi-tenancy*), garantindo que as operações de gestão consultem e manipulem os dados dentro do contexto da oficina correspondente.

## Banco de dados

- PostgreSQL como banco relacional.
- Flyway para versionamento e execução de migrations.
- Hibernate com `ddl-auto: validate` para validação do mapeamento das entidades.

## Testes automatizados

O projeto possui testes unitários e de integração utilizando JUnit 5, Spring Boot Test e MockMvc.

**Última execução registrada em 18/12/2026:**

- 176 testes executados.
- 0 falhas.
- 0 erros.
- Build concluído com sucesso.

## Evidências dos testes automatizados

Execução da suíte de testes utilizando Maven:

![Resultado dos testes](imagens/testes-maven.png)

## Sobre o projeto

Este é um projeto próprio de desenvolvimento de software, criado para aplicar conhecimentos de engenharia de backend, desenvolvimento de APIs REST, persistência de dados, segurança e testes automatizados.

O repositório público apresenta a documentação e as decisões técnicas do projeto. O código-fonte permanece em repositório privado.

**Desenvolvedor:** Magno Furtado Nóbrega

[GitHub](https://github.com/magnofnobrega) · [LinkedIn](https://linkedin.com/in/magnofnobrega)

## Arquitetura do sistema

```mermaid
flowchart TD
    A[Cliente / Aplicação] --> B[API REST]
    B --> C[Spring Security + JWT]
    C --> D[Controllers]
    D --> E[Services]
    E --> F[Repositories]
    F --> G[(PostgreSQL)]

    H[Flyway] --> G

    E -.-> I[Regras de negócio]
    E -.-> J[Isolamento por oficina]
```
