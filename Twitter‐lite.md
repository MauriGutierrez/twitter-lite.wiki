Twitter-lite Overview
This project implements a Twitter-like backend using Clean Architecture principles, separating the application into clear layers for scalability, maintainability, and testability. The main layers and data flow are illustrated below.

![Twitter-lite](https://github.com/user-attachments/assets/1b09c710-fa35-4da1-993d-3c769f34bab9)

HTTP Handlers:
* Technologies /tech used: net/http, gorilla/mux
* Responsibilities: Parse/validate HTTP requests, call services

Use Cases:
* Technologies /tools used: Plain Go structs
* Responsibilities: Business logic: post, like, follow, timeline

Repositories:
* Technologies /tools used: In-memory maps(with mutual exclusion to avoid race conditions)
* Responsibilities: Data persistence and retrieval

Domain Entities:
* Technologies /tools used: Plain Go structs
* Responsibilities: Users, Tweets, validation logic

Health Check:
* Technologies /tools used: Simple Go handler
* Responsibilities: Exposes app/env info for monitoring

Logging
* Technologies /tools used: Uber zap
* Responsibilities: App-level warnings/errors (where used)

Testing
* Technologies /tools used: Go’s testing, testify, mock functions
* Responsibilities: Unit and integration tests

Data Flow:
**Tweets, Likes, Follows** are stored in-memory using maps + sync.RWMutex for thread safety.

**Users **are stored in both in-memory and persisted in Postgres for durability (Dockerized).

**Timeline**: Service layer fetches all tweets for the user’s followees, sorts and paginates them before returning.

**Health Handler** exposes /health with basic environment/app info.

### Proyect file directory layout

cmd/api/main.go          # Entry point

cmd/api/routes/          # HTTP route registration, handlers

internal/domain/         # Entities: user, tweet, errors

internal/usecase/        # Services: create user, post tweet, timeline, etc.

internal/platform/       # Logger, http helpers, repository impls (memory/postgres)

tests/                   # Unit and integration tests
