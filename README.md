# Task Tracker

A small tutorial task-tracking application built with Java and Spring Boot.

This repository is a learning exercise based on [Devtiro's Build a Task App with Spring Boot](https://www.youtube.com/watch?v=M2U4_t_PSRM) tutorial. I created it to expand my knowledge beyond C#, my familiar language, and gain practical experience with Java and its ecosystem.

<a href="https://www.youtube.com/watch?v=M2U4_t_PSRM">
  <img src="hq720.avif" alt="Devtiro tutorial thumbnail" width="720">
</a>

## About the project

This is intentionally a simple backend project rather than a production application. It demonstrates a REST API for managing tasks and covers common Spring application concepts such as controllers, DTOs, entities, validation, services, repositories, exception handling, and DTO-to-domain mapping.

The original tutorial also includes a frontend application and supporting learning material:

- [Tutorial video](https://www.youtube.com/watch?v=M2U4_t_PSRM)
- [Devtiro task app course page](https://www.devtiro.com/build/task-app-v2/)
- [Devtiro YouTube channel](https://www.youtube.com/@devtiro)

## Technology

- Java 25
- Spring Boot 4.1
- Spring Web MVC
- Spring Data JPA
- H2 database
- Maven
- Docker Compose for running the tutorial frontend

## API

The backend exposes task operations under `/api/v1/tasks`:

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/v1/tasks` | List tasks |
| `POST` | `/api/v1/tasks` | Create a task |
| `PUT` | `/api/v1/tasks/{taskId}` | Update a task |
| `DELETE` | `/api/v1/tasks/{taskId}` | Delete a task |

## Running the backend

Requirements:

- Java 25
- Maven, or the included Maven wrapper

Start the Spring Boot application:

```bash
./mvnw spring-boot:run
```

On Windows, use:

```powershell
.\mvnw.cmd spring-boot:run
```

The API will run on `http://localhost:8080`.

## Running the frontend

The included Docker Compose configuration starts the frontend from its published container image:

```bash
docker compose up
```

The frontend will be available at `http://localhost:3000` and will connect to the backend on port `8080`.