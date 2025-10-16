# Step 1: Use Eclipse Temurin JDK 17 base image 
FROM eclipse-temurin:17-jdk

# Step 2: Add maintainer info
LABEL maintainer="varadmule17@gmail.com"

# Step 3: Set working directory inside the container
WORKDIR /app

# Step 4: Copy jar file from target folder to container
COPY target/*.jar /app/docker-demo.jar

# Step 5: Expose port (Spring Boot default = 8080)
EXPOSE 8080

# Step 6: Run the jar file
ENTRYPOINT ["java", "-jar", "docker-demo.jar"]
