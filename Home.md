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



