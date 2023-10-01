# Welcome to the shipping-api wiki!

### Step 1: Build a JAR File

1. Navigate to the directory of root project folder `cd shipping-api`. 
2. Open a terminal or command prompt and run the following command to build a Docker image:
`mvn clean package`

### Step 2: Build a Docker Image

1. Navigate to the directory containing Dockerfile `cd shipping-api`. 
2. Open a terminal or command prompt and run the following command to build a Docker image:
`docker build -t shipping-api .`

### Step 3: Run a Docker Container

After building the Docker image, run a Docker container from it using the following command:
`docker run -p 8080:8080 shipping-api`

###  Step 4: Access Swagger UI
Open a web browser and go to the following URL: [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)