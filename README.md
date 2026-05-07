# Central Config Repository

Centralized configuration repository for Spring Cloud Config Server.

This repository stores all external configuration files for microservices.

## Purpose

Used as the backend Git repository for Spring Cloud Config Server.

## Repository Structure

```text
centralconfig/
 ├── application.properties
 ├── order-service.properties
 ├── order-service-dev.properties
 ├── order-service-prod.properties
```

## Naming Convention

Spring Cloud Config uses:

```text
{application-name}-{profile}.properties
```

Example:

```text
order-service-dev.properties
```

## Example Configuration

### order-service-dev.properties

```properties
server.port=8081
custom.message=Hello from Config Server Dev Environment
```

## How It Works

```text
Client Application Starts
        ↓
Calls Config Server
        ↓
Config Server Reads GitHub Repository
        ↓
Returns Matching Properties File
```

## Supported Profiles

- dev
- qa
- prod

## Best Practices

- Keep secrets outside Git
- Use environment-specific configuration
- Keep common properties in application.properties
- Use encrypted properties for sensitive data

## Accessed By

- Spring Cloud Config Server

## Tech Stack

- GitHub
- Spring Cloud Config
- Properties/YAML configuration

## Learning Objectives

This repository demonstrates:

- Centralized configuration management
- Git-backed configuration
- Environment-based property management
- Spring Cloud Config integration
