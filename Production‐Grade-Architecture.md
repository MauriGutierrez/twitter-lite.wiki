## Productive Environment

If this system were to be deployed in a real-world, production environment supporting high traffic and many users, the architecture and technology choices would evolve as follows:

### Components

**API Gateway**
* Technology / Service: AWS API Gateway
* Justification: Centralized routing, SSL termination, rate limiting

**Backend Services**
* Technology / Service: Multiple Go microservices
* Justification: Scale out by function: tweets, users, follows, likes

**User Storage**
* Technology / Service: PostgreSQL (Cloud-managed: AWS RDS)
* Justification: Strong consistency, indexing, transactional integrity

**Tweet Storage**
* Technology / Service: Sharded PostgreSQL OR DynamoDB (NoSQL)
* Justification: Scale horizontally, handle high write throughput, especially for high demands and low latency

**Follows/Likes**
* Technology / Service: Redis (Sets/Sorted Sets)
* Justification: Fast set ops, efficient to compute timelines/follows

**Timeline Caching**
* Technology / Service: Redis(shared distributed storage) or Memcached(small one instance pod)
* Justification: Fast reads, speed up timeline loads

**Background Jobs**
* Technology / Service: AWS SQS/SNS, Kafka or Go workers, consumers
* Justification: Async fan-out, heavy/slow processing

**Authentication**
* Technology / Service: OAuth2/JWT, Auth0, Cognito(AWS)
* Justification: Secure endpoints, prevent spoofing

**Monitoring**
* Technology / Service: Grafana, Datadog, Kibana, New Relic, Sentry
* Justification: Metrics, logs, health-checks, alerting, latency, error rate/s

**Containerization**
* Technology / Service: Docker, Kubernetes
* Justification: Portability, autoscaling, CI/CD

![Twitter-Prod](https://github.com/user-attachments/assets/307adc53-0b6c-46bd-8740-fa621a52fba1)

### Key Decisions & Why

**Clean Architecture** keeps code modular and testable—business logic does not depend on infrastructure.

**In-memory for demo, DB for prod**: In-memory is fast for tests/dev; Postgres and Redis for real durability and scale.

**Concurrent timeline aggregation**: Timeline is built using Go concurrency for scalability in reads.

**All endpoints covered with tests**: Promotes reliability and maintainability.

**Extensible for growth**: Adding new persistence (e.g., Redis, Kafka) only requires new repo/service adapters.
