FROM openjdk:17
WORKDIR /app
COPY mvnw .
COPY pom.xml .
COPY src ./src
RUN ./mvnw clean package -DskipTests
EXPOSE 8081
CMD ["java", "-jar", "target/hospital-backend-0.0.1-SNAPSHOT.jar"]
