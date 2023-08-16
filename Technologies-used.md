This page contains a list of all technologies and tools used in the project. These technologies were selected mainly for the purpose of experimentation and learning, so some of them may not be the best/most optimal choice for this given project.

This doc was divided into parts in order to make lookup easier.

## Backend

- Java - Main Language
- Spring - Main Framework
  - Spring for Graphql - used to create GraphQl queries for Anilist API
  - Feign Client - used for communication between microservices in the backend 
  - Actuator + Grafana - Used to collect metrics
- Gradle (with Groovy) - Build Tool

## Frontend

- Typescript - Main Language
- React - Main Framework
- npm - Package Manager
- Redux - State Management

## Infrastructure

- AWS - Cloud Infrastructure Provider
- Terraform - IaC tool
- Docker and Kubernetes
- Keycloak - Main authentication tools for both front and backend
- PostgreSQL - Database for each microservice

## CI/CD
- Github Actions - As CI/CD tool
- Appium - Automated End-To-End tests

## Other
- Stoplight - API Documentation Creation Tool
- Git-crypt - for securing secrets for kubernetes
- OpenAPI Generator - used for generating Models / API interfaces for Front- and Backend
- Prettier - Linter for both front and backend