FROM maven:3.9.16
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests
RUN mv target/petclinc-1.0.jar petclinc.jar 
EXPOSE 8080
CMD ["java", "-jar", "petclinc.jar"]