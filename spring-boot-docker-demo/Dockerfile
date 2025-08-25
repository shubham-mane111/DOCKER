
FROM openjdk:17-jdk-slim
WORKDIR /app
COPY /target/spring-boot-docker-demo-0.0.1-SNAPSHOT.jar /app/spring-boot-docker-demo-0.0.1-SNAPSHOT.jar
EXPOSE 8080
ENTRYPOINT [ "java", "-jar" , "spring-boot-docker-demo-0.0.1-SNAPSHOT.jar" ]