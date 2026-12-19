# GitHub Actions CI/CD Pipeline

A Java (Spring MVC) web application with a complete CI/CD workflow built on
GitHub Actions: Maven build, tests, code-style check, security scan, and a
Docker image published to Amazon ECR. Created while learning DevOps.

## Pipeline: "Build WF"
Triggers: push and pull request to `main`, manual run (`workflow_dispatch`),
and a daily schedule (14:10 UTC).

| Job | What it does |
|---|---|
| Build | Checks out code, runs `mvn install`, uploads the WAR as the `vprofile-app` artifact |
| Testing | Runs `mvn test` and Checkstyle (after Build) |
| Security_Scan | Scans the repo with Trivy and uploads `trivy-result.json` (after Build) |
| Build_and_publish | On `main` only: logs in to AWS, builds the Docker image from `Docker-files/app/multistage/Dockerfile`, tags it with the commit SHA and pushes it to ECR |

Flow: Build → (Testing + Security_Scan) → Build_and_publish

## Repository Structure
| Path | Purpose |
|---|---|
| .github/workflows | The GitHub Actions workflow |
| Docker-files      | Dockerfiles, including the multistage app image |
| ansible           | Ansible playbooks |
| src, pom.xml      | Java application and Maven build |
| docker-compose.yml| Run the stack locally |

## Prerequisites
- JDK 21, Maven 3, MySQL 8, Docker and Docker Compose

## Technologies
Spring MVC, Spring Security, Spring Data JPA, Maven, JSP, Tomcat, MySQL,
Memcached, RabbitMQ, ElasticSearch, Docker, Amazon ECR, Trivy, GitHub Actions, Ansible

## Setup for the Pipeline
**Secrets:** `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`
**Variables:** `AWS_REGION`
**Environment:** `githubSecurityDocker`
**ECR repository:** `githubactions`

## Database
`mysql -u <user_name> -p accounts < src/main/resources/db_backup.sql`

## Run Locally
`docker-compose up`

## What I Learned
- Multi-job workflows with dependencies (`needs`)
- Uploading build artifacts and security reports
- Scanning with Trivy
- Building and pushing Docker images to Amazon ECR from CI

