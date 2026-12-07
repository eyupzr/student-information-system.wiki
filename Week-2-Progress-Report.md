# Week 2 Progress Report

## Completed Tasks
- Added .env.example and a minimal C++ application that connects to PostgreSQL via libpqxx.
- Created the application Dockerfile and built the image.
- Implemented an idempotent start.sh (network, volume, PostgreSQL, readiness check, application container).
- Implemented stop.sh and status.sh.
- Pushed the application image to Docker Hub (v0.1 and latest).
- Opened and merged pull requests with self-review checklists.

## Current Status
Docker orchestration works end to end. The application only checks the database connection so far.

## Next Week
- Design the students table and implement CRUD with transactions.
- Add error handling, input validation and logging.
- Write unit and integration tests.
- Add GitHub Actions CI, reset.sh, push.sh, INSTALL.md and MANUAL.md.