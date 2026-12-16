FROM eclipse-temurin:21-jdk-alpine
WORKDIR /src
COPY gradlew settings.gradle build.gradle ./
COPY gradle gradle
COPY src src
RUN chmod +x gradlew && ./gradlew bootJar --no-daemon
EXPOSE 8000
ENTRYPOINT ["java", "-jar", "build/libs/catalog-0.2.0.jar"]
