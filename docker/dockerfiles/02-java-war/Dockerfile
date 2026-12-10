# Learning template based on the WAR + Tomcat example in the training handout.
# Build the WAR first (for example with Maven) so target/app.war exists.
FROM tomcat:9.0

COPY target/app.war /usr/local/tomcat/webapps/app.war
EXPOSE 8080
