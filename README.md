# Serviço de cursos EAD

API REST em Java para gerenciar cursos, módulos, aulas e inscrições de usuários.

## Tecnologias

Java 11, Spring Boot, Maven, Spring Data JPA e PostgreSQL.

## Execução local

Na raiz, configure o PostgreSQL em `src/main/resources/application.yml`. Use `docker compose up -d` para iniciar o banco local e `./mvnw spring-boot:run` para iniciar a aplicação. Execute `./mvnw test` para rodar a suíte.

## Origem do projeto

Este projeto foi desenvolvido originalmente na minha conta anterior, [`lualgoritmo`](https://github.com/lualgoritmo/courseead). Trouxe o repositório para esta conta com o histórico de commits preservado.
