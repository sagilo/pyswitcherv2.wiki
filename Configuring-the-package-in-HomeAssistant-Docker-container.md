Make sure the package is [installed and configured](https://github.com/sagilo/pyswitcherv2/blob/master/README.md) properly

1. First we need to pull the container  
`sudo docker pull homeassistant/home-assistant:latest`
2. Run Home Assistant container
	```
	docker run --name=Home-Assistant -d \
		--env="TZ=Asia/Jerusalem" \
		--v="/path/to/your/config:/config:rw" \
		--net=host \
		--restart=always \
		--detach=true -t \
		homeassistant/home-assistant:latest \
		python -m homeassistant --config /config
	```
* notice the path `/path/to/your/config` which should be set according to your config directory

3. Go to your config directory and create a new directory named `custom_components`, in it, create a new directory named `switcher`, should be something like `/path/to/your/config/custom_components/switch`

4. Copy the component file [switcher2.py](https://github.com/sagilo/pyswitcherv2/blob/master/homeassistant-component/switcher2.py) to newly created `Switch` directory.

5. Test: Connect to the container  
`sudo docker exec -i -t Home-Assistant /bin/bash`
6. Install the script through `pip`  
`sudo pip install pyswitcherv2`
7. Follow that guide to get to configuration [Capturing pcap](https://github.com/sagilo/pyswitcherv2/wiki/Capturing-pcap-file-using-Android-device) (Put your pcap file in a temp folder in the container)
8. Test: Run a command within the container  
`pyswitcherv2 -m get_state`
9. If no errors comes up, configure [Switcher in HomeAssistant](https://github.com/sagilo/pyswitcherv2/wiki/Using-Switcher-in-HomeAssistant)

If you run into any issues, please submit an issue.