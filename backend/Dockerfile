FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

COPY target/quiz-builder-backend-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 9096

CMD ["java", "-jar", "app.jar"]