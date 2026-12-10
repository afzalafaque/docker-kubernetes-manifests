# Java WAR on Tomcat

This example expects a Maven-built WAR at `target/app.war` in the Docker build context.

```bash
mvn clean package
docker build -t java-war-app:dev -f docker/dockerfiles/02-java-war/Dockerfile .
docker run --rm -p 8080:8080 java-war-app:dev
```

The exact URL context path depends on the WAR filename and application configuration. Confirm the Tomcat image tag and Java compatibility for your application.
