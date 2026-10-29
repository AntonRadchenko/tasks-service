# Tasks Service

Микросервис задач на Go (gRPC + PostgreSQL). Работает в паре с [users-service](https://github.com/AntonRadchenko/users-service): при создании задачи, при смене владельца и при запросе задач пользователя tasks-service по gRPC спрашивает users-service, существует ли такой пользователь.

```
grpcurl ──► tasks-service :50052 ──gRPC GetUser──► users-service :50051
                  │                                       │
                  └────────────► PostgreSQL :5432 ◄───────┘
                              task_structs      user_structs
```

**Стек:** Go 1.24, gRPC, GORM, PostgreSQL, bcrypt. Proto-контракты вынесены в отдельный репозиторий [project-protos](https://github.com/AntonRadchenko/project-protos) (v1.0.4) и подтягиваются автоматически через Go modules.

## Что нужно установить

- Go 1.24+
- Docker
- [grpcurl](https://github.com/fullstorydev/grpcurl) для проверки ручек (`brew install grpcurl`)

## Быстрый старт

Нужны два сервиса, поэтому понадобятся три терминала: users-service, tasks-service и один для проверки.

### 1. Запуск базы данных (PostgreSQL)

```bash
docker run --name services-postgres \
    -e POSTGRES_USER=postgres \
    -e POSTGRES_PASSWORD=yourpassword \
    -e POSTGRES_DB=postgres \
    -p 5432:5432 \
    -d postgres:16
```

Параметры подключения (зашиты в `internal/database/db.go` обоих сервисов):
- Host: localhost
- Port: 5432
- User: postgres
- Password: yourpassword
- DB: postgres
- SSL Mode: disable

### 2. Создание таблиц

Миграций в проекте нет, поэтому таблицы создаются один раз вручную (подождите пару секунд после запуска контейнера):

```bash
docker exec -i services-postgres psql -U postgres -d postgres <<'SQL'
CREATE TABLE IF NOT EXISTS user_structs (
    id         BIGSERIAL PRIMARY KEY,
    email      TEXT NOT NULL UNIQUE,
    password   TEXT NOT NULL,
    created_at TIMESTAMPTZ,
    updated_at TIMESTAMPTZ,
    deleted_at TIMESTAMPTZ
);

CREATE TABLE IF NOT EXISTS task_structs (
    id         BIGSERIAL PRIMARY KEY,
    user_id    BIGINT NOT NULL,
    task       TEXT,
    is_done    BOOLEAN,
    created_at TIMESTAMPTZ,
    updated_at TIMESTAMPTZ,
    deleted_at TIMESTAMPTZ
);

CREATE INDEX IF NOT EXISTS idx_task_structs_user_id ON task_structs (user_id);
SQL
```

### 3. Запуск users-service (порт 50051)

Терминал 1:

```bash
git clone https://github.com/AntonRadchenko/users-service.git
cd users-service
go run ./cmd/server
```

### 4. Запуск tasks-service (порт 50052)

Терминал 2:

```bash
git clone https://github.com/AntonRadchenko/tasks-service.git
cd tasks-service
go run ./cmd/server
```

*users-service должен быть запущен раньше: tasks-service подключается к нему по адресу `localhost:50051`.*

### 5. Проверка ручек

Терминал 3. Для grpcurl нужны `.proto` файлы:

```bash
git clone --branch v1.0.4 --depth 1 https://github.com/AntonRadchenko/project-protos.git
cd project-protos
```

## gRPC методы

| Сервис | Метод | Что делает |
|---|---|---|
| tasks (`:50052`) | `CreateTask` | Создать задачу (сначала проверяет, что пользователь существует) |
| tasks | `GetTask` | Получить задачу по id |
| tasks | `ListTasks` | Список всех задач |
| tasks | `ListTasksByUser` | Список задач пользователя (проверяет, что пользователь существует) |
| tasks | `UpdateTask` | Изменить `task`, `is_done` и/или `user_id` (новый `user_id` тоже проверяется) |
| tasks | `DeleteTask` | Удалить задачу |
| users (`:50051`) | `CreateUser`, `GetUser`, `ListUsers`, `UpdateUser`, `DeleteUser` | CRUD пользователей, см. [users-service](https://github.com/AntonRadchenko/users-service) |

Валидация: пустая задача, `user_id = 0` и обновление без полей возвращают ошибку; `is_done` по умолчанию `false`.

## Примеры запросов (grpcurl)

Выполнять из папки `project-protos`. Сценарий идёт по порядку: пользователь получит `id = 1`, задача тоже `id = 1`.

**1) Создать пользователя (users-service):**
```bash
grpcurl -plaintext -import-path . -proto proto/user/user.proto \
    -d '{"email": "user@example.com", "password": "123"}' \
    localhost:50051 user.UserService/CreateUser
```

**2) Создать задачу:**
```bash
grpcurl -plaintext -import-path . -proto proto/task/task.proto \
    -d '{"task": "Написать README", "is_done": false, "user_id": 1}' \
    localhost:50052 task.TaskService/CreateTask
```

**3) Получить задачу по id:**
```bash
grpcurl -plaintext -import-path . -proto proto/task/task.proto \
    -d '{"id": 1}' \
    localhost:50052 task.TaskService/GetTask
```

**4) Список всех задач:**
```bash
grpcurl -plaintext -import-path . -proto proto/task/task.proto \
    -d '{}' \
    localhost:50052 task.TaskService/ListTasks
```

**5) Список задач пользователя:**
```bash
grpcurl -plaintext -import-path . -proto proto/task/task.proto \
    -d '{"user_id": 1}' \
    localhost:50052 task.TaskService/ListTasksByUser
```

**6) Обновить задачу:**
```bash
grpcurl -plaintext -import-path . -proto proto/task/task.proto \
    -d '{"id": 1, "is_done": true}' \
    localhost:50052 task.TaskService/UpdateTask
```

**7) Удалить задачу:**
```bash
grpcurl -plaintext -import-path . -proto proto/task/task.proto \
    -d '{"id": 1}' \
    localhost:50052 task.TaskService/DeleteTask
```

**8) Проверка связи между сервисами.** Создание задачи для несуществующего пользователя должно вернуть ошибку вида `user 999 not found: ...`:
```bash
grpcurl -plaintext -import-path . -proto proto/task/task.proto \
    -d '{"task": "Ghost task", "user_id": 999}' \
    localhost:50052 task.TaskService/CreateTask
```

## Структура проекта

```
cmd/server/main.go            # точка входа: БД → сервис → клиент users → gRPC-сервер
internal/
├── database/db.go            # подключение к PostgreSQL (GORM)
├── task/
│   ├── model.go              # модель таблицы task_structs
│   ├── repository.go         # работа с БД
│   └── service.go            # бизнес-логика и валидация
└── transport/grpc/
    ├── server.go             # запуск gRPC-сервера на :50052
    ├── handler.go            # реализация методов TaskService
    └── client.go             # gRPC-клиент к users-service
```

Слои: `handler` (gRPC) → `service` (логика) → `repository` (GORM).

## Остановка

В терминалах с сервисами нажать `Ctrl+C`, затем:

```bash
docker stop services-postgres && docker rm services-postgres
```
