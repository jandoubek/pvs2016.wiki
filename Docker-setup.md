### Deprecated

### Docker compose

docker-compose -f server-compose.yml up -d

### Docker commands for building images:

docker pull jetbrains/teamcity-server

docker build -t teamcity-docker-agent-android-base:0.1 .

docker build -t teamcity-docker-agent-android:0.1 .


### Docker commands for running images:

**Server**

docker run -it --name teamcity-server-instance -v /Users/martin/development/teamcity/data/:/data/teamcity_server/datadir -v /Users/martin/development/teamcity/logs/:/opt/teamcity/logs -p 8111:8111 jetbrains/teamcity-server

**Agent**

docker run -it --link teamcity-server-instance -e SERVER_URL="teamcity-server-instance:8111" -v /Users/lukas/development/teamcity/agent/:/data/teamcity_agent/conf teamcity-docker-agent-android:0.1


**Run bash in container**
docker exec -i -t "unique_part_of_id" /bin/bash