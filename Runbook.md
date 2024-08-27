# Internship Project Setup Runbook

## Step 1: Install Git
```
sudo apt-get install git
```
## Step 2: Clone the Project Repository
```
git clone git@github.com:mentorchita/internship_project.git
```
## Step 3: Install Docker
```
vim docker_inst.sh

sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo \"$VERSION_CODENAME\") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`
bash docker_inst.sh
```
## Step 4: Create and Edit Backend Dockerfile
```
cd internship_project/
vim Dockerfile

FROM gradle:7.2-jdk11 AS build
WORKDIR /app
COPY . .
RUN chmod +x scripts/pgsql_restore.sh
RUN gradle build -x test

FROM postgres:13-alpine AS db-setup
WORKDIR /db
COPY --from=build /app/backup/2024-08-19.dump /db/2024-08-19.dump
COPY --from=build /app/scripts/pgsql_restore.sh /db/pgsql_restore.sh
RUN chmod +x /db/pgsql_restore.sh && /db/pgsql_restore.sh 2024-08-19.dump

FROM gradle:7.2-jdk11 AS test
WORKDIR /app
COPY . .
COPY --from=db-setup /db/2024-08-19.dump /app/backup/2024-08-19.dump
COPY --from=db-setup /db/pgsql_restore.sh /app/scripts/pgsql_restore.sh
RUN chmod +x scripts/pgsql_restore.sh
RUN ./scripts/pgsql_restore.sh 2024-08-19.dump && gradle test
RUN gradle build

FROM tomcat:9.0.50-jdk11
RUN apt-get update && apt-get install -y postgresql-client
COPY --from=build /app/build/libs/*.war /usr/local/tomcat/webapps/ROOT.war
EXPOSE 8080
CMD ["catalina.sh", "run"]
```
## Step 5: Create and Edit Frontend Dockerfile
```
vim frontend/Dockerfile

FROM node:14
WORKDIR /app/frontend
COPY frontend/package*.json ./
RUN npm install
COPY ./frontend/ ./
EXPOSE 3000
CMD ["npm", "start"]
```
## Step 6: Create and Edit Docker Compose File
```
vim docker-compose.yml

version: '3.8'

services:

  backend:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: backend
    ports:
      - "8080:8080"
    depends_on:
      - postgres
      - mongo
      - redis
    env_file:
      - .env

  frontend:
    build:
      context: .
      dockerfile: ./frontend/Dockerfile
    container_name: frontend
    ports:
      - "3000:3000"
    depends_on:
      - backend
    env_file:
      - .env

  postgres:
    image: postgres:latest
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

 redis:
    image: redis:latest
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  mongo:
    image: mongo:latest
    environment:
      MONGO_INITDB_DATABASE: ${MONGO_INITDB_DATABASE}
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db

volumes:
  postgres_data:
  redis_data:
  mongo_data:
```
## Step 7: Create and Edit Environment File
```
vim .env

# Postgres Configuration
POSTGRES_DB=database
POSTGRES_USER=user
POSTGRES_PASSWORD=password
POSTGRES_PORT=5432
POSTGRES_HOST=postgres

# MongoDB Configuration
MONGO_INITDB_DATABASE=schedules

# Redis Configuration
REDIS_PORT=6379

REACT_APP_API_BASE_URL=http://3.126.106.227:8080/
```
## Step 8: Update .gitignore
```
vim .gitignore

.env
```
## Step 9: Configure Hibernate
```
vim src/main/resources/hibernate.properties

hibernate.connection.url=jdbc:postgresql://${POSTGRES_HOST}:${POSTGRES_PORT}/${POSTGRES_DB}
hibernate.connection.username=${POSTGRES_USER}
hibernate.connection.password=${POSTGRES_PASSWORD}
```
## Step 10: Configure Cache
```
vim src/main/resources/cache.properties

redis.address = redis://redis:${REDIS_PORT}
```
## Step 11: Configure MongoDB
```
vim src/main/resources/mongo.properties

mongo.local.current.database=${MONGO_INITDB_DATABASE}
```
## Step 12: Launch Docker Containers and Verify the Status of the Containers
```
docker-compose up --build -d
docker-compose ps -a
```
## Step 13: Install Nginx
```
sudo apt-get update
sudo apt-get install nginx
```
## Step 14: Configure Nginx as a Load Balancer
Edit the Nginx configuration file to set up load balancing.
```
sudo vim /etc/nginx/sites-available/class_schedule

server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /api {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

}

nginx -t
sudo ln -s /etc/nginx/sites-available/class_schedule /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo systemctl restart nginx
sudo systemctl enable nginx
```

