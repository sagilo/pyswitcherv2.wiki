## Using the package in Home Assistant Docker container

Make sure the package is [installed and configured](https://github.com/sagilo/pyswitcherv2/blob/master/README.md) properly

Creating Home Assistant container
```
docker run --name=Home-Assistant -d \
	--env="TZ=Asia/Jerusalem" \
	--v="/path/to/your/config:/config:rw" \
	--net=host \
	--restart=always \
	--detach=true -t \
	homeassistant/home-assistant:latest
```
* notice the path `/path/to/your/config` which should be set according to your config directory

1. Go to your config folder and create a new directory named `custom_components`, in it, create a new directory named `switcher`.
So now you should have `/path/to/your/config/custom_components/switcher`

2. Copy the package files including your defined `credentials.json` to new created `Switcher` directory.

3. Connect to the container and make sure no errors comes up
   ```
   sudo docker exec -i -t Home-Assistant /bin/bash
   ```
4. Run a command within the container
   ```
   /path/to/your/config/custom_components/switcher/switcher.py -m get_state 
   ```
5. If everything is OK, configure [Switcher in HomeAssistant](https://github.com/sagilo/pyswitcherv2/wiki/Using-Switcher-in-HomeAssistant)
Make sure the commands are using the docker config path `/path/to/your/config/custom_components/switcher`

If you run into any issues, please submit an issue.