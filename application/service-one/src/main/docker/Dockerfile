FROM eclipse-temurin:11-jre

# environment
EXPOSE 8082

# When building from target/ context, jar is in same directory
ADD service-one.jar app.jar

# run app
RUN /bin/sh -c 'touch /app.jar'

ENTRYPOINT ["java", "-Xmx256m", "-Xss32m", "-Djava.security.egd=file:/dev/./urandom", "-jar", "/app.jar"]