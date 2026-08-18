FROM maven AS backend

WORKDIR /build

COPY . .

RUN mvn package

RUN mv target/*.jar App.jar

FROM eclipse-temurin:21-alpine

WORKDIR /app

COPY --from=backend /build/App.jar .

CMD ["java", "-jar", "App.jar"]

EXPOSE 8080
