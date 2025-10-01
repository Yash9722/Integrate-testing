# POC: Integrated testing in CI/CD (Docker + AWS)

## Overview
This PoC contains two services:
- **service-a**: Node.js API (connects to Postgres)
- **service-b**: Postgres database

Integration tests are executed using `docker-compose -f docker-compose.test.yml up -d` and running `tests/integration_test.sh` which calls the API endpoint.

## How to run locally
Requirements: Docker & docker-compose installed.

1. From repo root:
   docker-compose -f docker-compose.test.yml up --build
2. In another terminal, run:
   ./tests/integration_test.sh

## How CodeBuild will run (buildspec.yml)
- Start Docker daemon (privileged mode must be enabled in CodeBuild project)
- Run `docker-compose` to build and start both services
- Run the integration test script (`tests/integration_test.sh`)
- Build images and push to ECR on success

## Files included
- service-a/: Node.js app + Dockerfile
- service-b/: Postgres Dockerfile + init script
- docker-compose.test.yml : for integration testing
- buildspec.yml : for AWS CodeBuild
- tests/integration_test.sh : simple integration test script
