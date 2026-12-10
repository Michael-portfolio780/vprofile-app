# VProfile App

VProfile is a Java-based web application built with Spring MVC and Spring Security. It provides a user management portal with database-backed persistence, message queue integration, and deployment support using Docker and CI/CD workflows.

## Tech Stack ###

- Java 17
- Maven
- Spring Framework 6
- Spring MVC
- Spring Security
- Spring Data JPA / Hibernate
- MySQL
- RabbitMQ
- Memcached
- Elasticsearch
- JSP / JSTL
- Docker

## Project Structure

```text
vprofile-app/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── build.yml
│       └── deploy.yml
├── Docker-files/
│   ├── app/
│   ├── db/
│   └── web/
├── src/
│   ├── main/
│   │   ├── java/
│   │   ├── resources/
│   │   └── webapp/
│   └── test/
├── pom.xml
├── sonar-project.properties
├── README.md
└── .gitignore
```

## Features

- User registration and login
- Role-based authentication and authorization
- Database integration with MySQL
- File upload handling
- RabbitMQ messaging support
- Memcached caching support
- Elasticsearch integration
- JSP-based frontend views
- Dockerized deployment setup

## Prerequisites

Before running the project, make sure you have:

- Java 17+
- Maven 3.8+
- MySQL Server
- RabbitMQ
- Memcached
- Elasticsearch
- Apache Tomcat or another Java servlet container

## Configuration

The application configuration is defined in:

- `src/main/resources/application.properties`

Update database, RabbitMQ, Memcached, and Elasticsearch connection details according to your environment.

## Build

Run the following command from the project root:

```bash
mvn clean package
```

This will generate a WAR artifact that can be deployed to Tomcat or a similar servlet container.

## Run Locally

1. Start required services such as MySQL, RabbitMQ, Memcached, and Elasticsearch.
2. Update the properties file with your local environment values.
3. Build the project:

```bash
mvn clean package
```

4. Deploy the generated WAR file to Tomcat or run it using a compatible servlet container.

## Docker Support

This repository includes Docker configuration under the `Docker-files` directory for application, database, and web deployment setup.

## CI/CD

GitHub Actions workflows are added under `.github/workflows` for CI, build, and deployment automation.

## License

This project is intended for learning and application deployment workflows. Please check the repository policy or licensing terms used by the owner before production use.
