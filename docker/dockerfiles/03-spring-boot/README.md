# Spring Boot JAR container

The training handout describes building a JAR with Maven (`mvn clean package`) and running it with `java -jar`. This template uses a Java 17 runtime image and expects `target/app.jar`; change the copied filename or build output to match your project.

```bash
mvn clean package
docker build -t spring-boot-app:dev -f docker/dockerfiles/03-spring-boot/Dockerfile .
docker run --rm -p 9090:8080 spring-boot-app:dev
```

Test the application's actual endpoint; it may not serve a page at `/`.
