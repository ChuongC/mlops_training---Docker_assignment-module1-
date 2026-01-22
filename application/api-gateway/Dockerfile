#FROM eclipse-temurin:11-jre-alpine 

# # environment
# EXPOSE 8080

# # executable ADD @project.artifactId@-@project.version@.jar app.jar
# ADD target/api-gateway.jar app.jar

# # run app as user 'booter'
# RUN /bin/sh -c 'touch /app.jar'
# ENTRYPOINT ["java", "-Xmx256m", "-Xss32m", "-Djava.security.egd=file:/dev/./urandom","-jar","/app.jar"]

FROM maven:3.9.6-eclipse-temurin-11-alpine AS packaging

WORKDIR /app

# Copy pom first and resolve dependencies
COPY pom.xml .
RUN mvn -B -e dependency:resolve

# Copy the full project & build
COPY src ./src
RUN mvn -B -e clean package -DskipTests

# --- Stage 2: Create the runtime image ---
FROM eclipse-temurin:11-jre-alpine

# Environment
EXPOSE 8080

# Copy the JAR from the builder stage
COPY --from=packaging /app/target/api-gateway.jar /app.jar

# Ensure JAR exists (optional)
RUN /bin/sh -c 'touch /app.jar'

ENTRYPOINT ["java", "-Xmx256m", "-Xss32m", "-Djava.security.egd=file:/dev/./urandom", "-jar", "/app.jar"]