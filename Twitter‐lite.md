Twitter-lite Overview
This project implements a Twitter-like backend using Clean Architecture principles, separating the application into clear layers for scalability, maintainability, and testability. The main layers and data flow are illustrated below.

![Twitter-lite](https://github.com/user-attachments/assets/1b09c710-fa35-4da1-993d-3c769f34bab9)

HTTP Handlers:
* Technologies/Tools Used: net/http, gorilla/mux
* Responsibilities: Parse/validate HTTP requests, call services

Use Cases:
* Technologies/Tools Used: Plain Go structs
* Responsibilities: Business logic: post, like, follow, timeline

Repositories:
* Technologies/Tools Used: In-memory maps(with mutexes for safe concurrency)
* Responsibilities: Data persistence and retrieval

Domain Entities:
* Technologies/Tools Used: Plain Go structs
* Responsibilities: Users, Tweets, validation logic

Health Check:
* Technologies /tools used: Simple Go handler
* Responsibilities: Exposes app/env info for monitoring

Logging
* Technologies/Tools Used: Uber zap
* Responsibilities: App-level warnings/errors (where used)

Testing
* Technologies/Tools Used: Go’s testing, testify, mock functions
* Responsibilities: Unit and integration tests

Data Flow:
**Tweets, Likes, Follows** are stored in-memory using maps + sync.RWMutex for thread safety.

**Users **are stored in both in-memory and persisted in Postgres for durability (Dockerized).

**Timeline**: Service layer fetches all tweets for the user’s followees, sorts and paginates them before returning.

**Health Handler** exposes /health with basic environment/app info.

**Testing**: All use cases and repositories are covered by automated unit and integration tests.

### Project Directory Layout

cmd/api/main.go          # Entry point

cmd/api/routes/          # HTTP route registration, handlers

internal/domain/         # Entities: user, tweet, errors

internal/usecase/        # Services: create user, post tweet, timeline, etc.

internal/platform/       # Logger, http helpers, repository impls (memory/postgres)

tests/                   # Unit and integration tests 
