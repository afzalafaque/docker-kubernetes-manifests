# Runtime image for a Spring Boot JAR built by Maven or Gradle.
# The build artifact must exist at target/app.jar in the build context.
FROM eclipse-temurin:17-jre

WORKDIR /app
COPY target/app.jar /app/app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
