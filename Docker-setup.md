TODO complete instalation description

**Server**

docker run -it --name teamcity-server-instance -v /Users/martin/development/teamcity/data/:/data/teamcity_server/datadir -v /Users/martin/development/teamcity/logs/:/opt/teamcity/logs -p 8111:8111 jetbrains/teamcity-server

**Agent**

docker run -it --link teamcity-server-instance -e SERVER_URL="teamcity-server-instance:8111" -v /Users/lukas/development/teamcity/agent/:/data/teamcity_agent/conf teamcity-docker-agent-android:0.1
