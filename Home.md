# Welcome to the shipping-api wiki!

### Step 1: Build a Docker Image

Navigate to the directory containing your Dockerfile and your Spring Boot application's JAR file. Open a terminal or command prompt and run the following command to build a Docker image:
`docker build -t shipping-api .`

### Step 2: Run a Docker Container

After building the Docker image, you can run a Docker container from it using the following command:
`docker run -p 8080:8080 shipping-api`

###  Step 2: Access Swagger UI:
Open a web browser and go to the following URL: `http://localhost:8080/swagger-ui/index.html`