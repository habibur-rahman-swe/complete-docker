# Stage 1: Build the Spring Boot application using Maven
FROM maven:3.9.9-eclipse-temurin-21 AS build

# Set the working directory inside the container
WORKDIR /app

# Copy the Maven wrapper and project descriptor first (for Docker layer caching)
COPY mvnw .
COPY .mvn .mvn
COPY pom.xml .

# Download project dependencies (cached unless pom.xml changes)
RUN ./mvnw dependency:go-offline -B

# Copy the source code
COPY src src

# Compile and package the application into a JAR (skip tests for speed)
RUN ./mvnw clean package -DskipTests -B

# Stage 2: Run the application using a lightweight JRE
FROM eclipse-temurin:21-jre

# Set the working directory inside the container
WORKDIR /app

# Copy the built JAR from the build stage
COPY --from=build /app/target/*.jar app.jar

# Tell Docker the container listens on port 8080 at runtime
EXPOSE 8080

# Command to run the Spring Boot application when the container starts
ENTRYPOINT ["java", "-jar", "app.jar"]
