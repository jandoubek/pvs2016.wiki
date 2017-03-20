TODO complete instalation description

docker run -it --name teamcity-server-instance -v /Users/martin/development/teamcity/data/:/data/teamcity_server/datadir -v /Users/martin/development/teamcity/logs/:/opt/teamcity/logs -p 8111:8111 jetbrains/teamcity-server

docker run -it --link teamcity-server-instance -e SERVER_URL="teamcity-server-instance:8111” -v /Users/martin/development/teamcity/agent/:/data/teamcity_agent/conf jetbrains/teamcity-agent


