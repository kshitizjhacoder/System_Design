# Docker

This folder is for containerization and deployment-related notes for the URL Shortener project.

## Scope

Docker will be used for:
- packaging the Spring Boot application
- running the service locally
- orchestrating app, PostgreSQL, and Redis together
- preparing images for AWS deployment

## Expected Files

- `Dockerfile`
- `docker-compose.yml`
- optional `.dockerignore`
- environment configuration examples

## Container Setup

Typical local setup includes:
- application container
- PostgreSQL container
- Redis container

## Docker Responsibilities

- build the backend image
- expose the application port
- pass environment variables
- connect containers through a shared network
- support reproducible local development

## Example Workflow

1. Build the Spring Boot jar
2. Build the Docker image
3. Start services with Docker Compose
4. Verify the health endpoint
5. Push the image to AWS ECR

## AWS Deployment Use

The Docker image can be pushed to:
- AWS ECR for image storage
- AWS ECS Fargate for running the application

## Notes

Use Docker Compose for local development and testing. For production on AWS, keep PostgreSQL and Redis managed through RDS and ElastiCache instead of running them in the same container setup.
