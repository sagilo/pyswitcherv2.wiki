## To use Docker container of Home Assistant we need to setup the container

### After you made all the steps for [Setup Switcher Script](https://github.com/sagilo/pyswitcherv2/blob/master/README.md) script, you can continue

First, let's create Home Assistant container
```
docker run --name=Home-Assistant -d \
	--env="TZ=Asia/Jerusalem" \
	--v="/path/to/your/config:/config:rw" \
	--net=host \
	--restart=always \
	--detach=true -t \
	homeassistant/home-assistant:latest
```
* notice for the path `/path/to/your/config` that you need to define the config folder

1. Go to your path `/path/to/your/config` in create a new folder in there that will be called `custom_components` and in side create another for the script `switcher`.

2. Copy the script files including your defined `credentials.json` that you made in the [Setup Switcher Script](https://github.com/sagilo/pyswitcherv2/blob/master/README.md) into the path `/path/to/your/config/custom_components/switcher`.

3. Get into the container to check that everything is ok
   ```
   sudo docker exec -i -t Home-Assistant /bin/bash
   ```
4. And run the command within the container  
   ```
   /path/to/your/config/custom_components/switcher/switcher.py -m get_state 
   ```
5. If everything goes alright than continue to [Using Switcher in HomeAssistant](https://github.com/sagilo/pyswitcherv2/wiki/Using-Switcher-in-HomeAssistant) Guide.  
Just make sure that you're using your path in the commands `/path/to/your/config/custom_components/switcher`



For any other issues please open an issue task