# Stage 1: Build with Gradle and JDK 17
FROM gradle:8-jdk17 AS build
WORKDIR /workspace

COPY build.gradle settings.gradle gradlew ./
COPY gradle ./gradle
COPY src ./src

RUN sed -i 's/\r$//' gradlew && chmod +x gradlew && ./gradlew bootJar --no-daemon

# Stage 2: Runtime with JRE 17 only
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

RUN addgroup -S shoplite && adduser -S shoplite -G shoplite

COPY --from=build --chown=shoplite:shoplite /workspace/build/libs/shoplite.jar /app/shoplite.jar

USER shoplite

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=5s --start-period=25s --retries=5 \
  CMD wget -qO- "http://localhost:${SERVER_PORT:-8080}/actuator/health" | grep -q '"UP"' || exit 1

ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
