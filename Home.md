# Docker command

The command below will run a container with the following configuration:

1. Allow Docker to manage restarting the container on exit.
2. Run container as user with ID 1000.
3. Run in interactive mode (-it).
4. Mount override config file appsettings.Production.json in readonly mode. Note, you can copy the appsettings.json file from this repo to start with this.
5. Mount a directory for log files.
6. Pass the local timezone as an environment variable

`docker run --restart=always --name homeautio.mqtt.unifivideo --user=1000 -it -v /srv/homeautio.mqtt.unifivideo/appsettings.Production.json:/app/appsettings.Production.json:ro -v /srv/homeautio.mqtt.unifivideo/logs:/app/logs -e TZ=America/New_York i8beef/homeautio.mqtt.unifivideo:latest`