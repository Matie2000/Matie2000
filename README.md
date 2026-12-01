# Yaroslav Yefymovych

Computer Science student in Warsaw (VIZJA University, 2nd year). Java is my main language; I also work in Python, SQL and C++. Looking for a software engineering internship in Warsaw.

## Projects

| Project | What it is | Stack |
|---|---|---|
| [mini-sql-engine](https://github.com/Matie2000/mini-sql-engine) | A SQL query engine over CSV files, written from scratch stage by stage: tokenizer, parser, executor, joins. In progress | Java 21, no libraries |
| [ledger-service](https://github.com/Matie2000/ledger-service) | Double-entry ledger API: atomic transfers, idempotency keys, deadlock-free locking; concurrency tests run on H2 and on PostgreSQL in CI | Java 21, Spring Boot, Maven, Flyway, Testcontainers |
| [rate-limiter-spring-boot-starter](https://github.com/Matie2000/rate-limiter-spring-boot-starter) | Rate limiting as a Spring Boot starter: fixed window, sliding window and token bucket, own auto-configuration, 89 tests | Java 21, Spring Boot, Gradle multi-module |
| [durable-job-queue](https://github.com/Matie2000/durable-job-queue) | Database-backed job queue: workers claim jobs with `SKIP LOCKED`, retries with backoff, crash recovery through leases; tested on H2 and on PostgreSQL in CI | Java 21, Spring Boot, JDBC, Gradle, Testcontainers |
| [hybrid-search](https://github.com/Matie2000/hybrid-search) | Dependency-free document search: BM25 and vector similarity merged with Reciprocal Rank Fusion, with a measured comparison of the three | Python, pytest, mypy |
| [grant-deadline-tracker](https://github.com/Matie2000/grant-deadline-tracker) | REST API for tracking grant applications and deadlines, with a strict status workflow and 60 tests | Java 21, Spring Boot, JPA, Flyway, JUnit 5 |
| AI grant and deadline assistant (private, client work) | Telegram bot and web app a municipal agency has used daily since July 2026: hybrid search over 600+ documents, document generation, about 700 tests. Described in my [portfolio](https://github.com/Matie2000/portfolio) | Python, SQL, FastAPI, Claude API |
| [roblox-game](https://github.com/Matie2000/roblox-game) | Multiplayer game with server-side saves, an in-game economy and levels generated from code | Luau, Rojo |
| [monkey-typer](https://github.com/Matie2000/monkey-typer) | Typing game: the rules are separated from rendering and unit tested; CI builds on Linux and macOS | C++17, SFML 3, CMake |
| [java-coursework](https://github.com/Matie2000/java-coursework) | Template-method order processing and a `Thread` vs `Runnable` start-up benchmark | Java |
| [java-equipment-rental](https://github.com/Matie2000/java-equipment-rental) · [java-gym-membership-plans](https://github.com/Matie2000/java-gym-membership-plans) | Object-oriented programming coursework | Java, Maven |

## Contact

[LinkedIn](https://www.linkedin.com/in/yaroslav-yefymovych-6878a2434/)
