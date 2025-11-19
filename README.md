# Projeto de Comunidades de Aprendizagem Colaborativa e Global

Este é um projeto Spring Boot para uma plataforma de comunidades de aprendizagem.

## Tecnologias Utilizadas

* Java 17
* Spring Boot
* Spring Security com JWT
* PostgreSQL
* Maven

## Como Executar

1. **Clone o repositório:**
   ```bash
   git clone <URL_DO_REPOSITORIO>
   cd learning-communities
   ```

2. **Configure o banco de dados:**
   - Crie um banco de dados PostgreSQL chamado `learning_communities`.
   - Abra o arquivo `src/main/resources/application.properties` e atualize as seguintes propriedades com suas credenciais do PostgreSQL e um segredo JWT:
     ```properties
     spring.datasource.url=jdbc:postgresql://localhost:5432/learning_communities
     spring.datasource.username=SEU_USUARIO_POSTGRES
     spring.datasource.password=SUA_SENHA_POSTGRES
     jwt.secret=SEU_SEGREDO_JWT
     ```

3. **Execute a aplicação:**
   ```bash
   mvn spring-boot:run
   ```

A aplicação estará disponível em `http://localhost:8080`.

## Endpoints da API

* `POST /register`: Registra um novo usuário.
  - Corpo da requisição:
    ```json
    {
      "name": "Nome do Usuário",
      "email": "usuario@email.com",
      "password": "senha"
    }
    ```

* `POST /authenticate`: Autentica um usuário e retorna um token JWT.
  - Corpo da requisição:
    ```json
    {
      "username": "usuario@email.com",
      "password": "senha"
    }
    ```

## Estrutura do Projeto

O projeto segue uma estrutura modular para melhor organização e manutenibilidade:

- `config`: Configurações do Spring (Segurança, etc.).
- `controller`: Controladores REST para expor os endpoints da API.
- `dto`: Data Transfer Objects para transferir dados entre as camadas.
- `entity`: Entidades JPA que representam as tabelas do banco de dados.
- `exception`: Manipuladores de exceções globais.
- `repository`: Repositórios Spring Data JPA para acesso ao banco de dados.
- `security`: Classes relacionadas à segurança (JWT, Filtros).
- `service`: Lógica de negócios da aplicação.
- `vo`: Value Objects.


# Integrantes
Felipe Voidela Toledo - RM 98595

Gustavo Kenzo - RM 98481

Lucas Bandeira - RM 98640
