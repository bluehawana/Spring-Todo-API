# Todo API

A CRUD REST API for todo items built with Spring Boot, Spring Data JPA and an in-memory H2 database. Built as a course assignment (Java/Spring course, 2024, week 2).

## Tech stack

- Java 21, Spring Boot 3.2 (Spring Web, Spring Data JPA)
- H2 in-memory database with the H2 console enabled
- Maven (wrapper included)

## Endpoints

A todo has an `id`, a `title` and a `completed` flag.

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/todos` | List all todos |
| GET | `/api/todos/{id}` | Get one todo |
| POST | `/api/todos` | Create a todo |
| PUT | `/api/todos/{id}` | Update a todo |
| DELETE | `/api/todos/{id}` | Delete a todo |

## How to run

```bash
./mvnw spring-boot:run
```

The server listens on port 8090. The H2 console is at `http://localhost:8090/h2-console` (JDBC URL `jdbc:h2:mem:testdb`). Data is lost on restart.

## Notes

The assignment brief is in [requirements.md](requirements.md) (Swedish), and the submission report is in [documentation/personal_reflections.md](documentation/personal_reflections.md).

## Licence

See [LICENSE](LICENSE).
