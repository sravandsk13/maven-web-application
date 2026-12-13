# maven-web-application

A small Java Servlet/JSP Maven web application packaged as a WAR named
`maven-web-application.war`.

## Build the WAR

Install JDK 8+ and Maven, then run from this directory:

```bash
mvn clean package
```

The WAR will be created at:

```text
target/maven-web-application.war
```

## Run with Docker

Build the WAR first, then build and run the image:

```bash
docker build -t YOUR_DOCKERHUB_USERNAME/maven-web-application:1 .
docker run -d --name maven-web-app -p 8080:8080 YOUR_DOCKERHUB_USERNAME/maven-web-application:1
```

Open `http://localhost:8080/maven-web-application/`.

## Push to Docker Hub

```bash
docker login
docker push YOUR_DOCKERHUB_USERNAME/maven-web-application:1
```

Replace `YOUR_DOCKERHUB_USERNAME` with your Docker Hub username. The Dockerfile
expects the WAR to exist in `target/`, so run `mvn clean package` before
`docker build`.
