We will use '[command line switch](https://home-assistant.io/components/switch.command_line/)'

Here is the switch configuration:

```
  - platform: command_line
    switches:
      switcher:
        command_on: "/srv/homeassistant/bin/python3 /home/homeassistant/switcher.py -m on -c /home/homeassistant/credentials.json"
        command_off: "/srv/homeassistant/bin/python3 /home/homeassistant/switcher.py -m off -c /home/homeassistant/credentials.json"
        command_state: "/srv/homeassistant/bin/python3 /home/homeassistant/switcher.py -m get_state -c /home/homeassistant/credentials.json"
        friendly_name: Switcher
```

Let's explain:  
* `/srv/homeassistant/bin/python3` is the python path, I use virtual env to run HA so here I use the same path.    
* Absolute path to the script
* Script mode (`-m`)  
* Absolute path of `credentials.json`, since we can't know for sure where the script will be executed from, we can't be sure credentials.json file will be next to it, hence, mentioning the path.

Notice:
For `command_state`, HomeAssistant checks the application return code.  
0 means the switch should be ON and 1 means OFF.  
This is obviously reflected in the script and 0 will be returned when Switcher is ON, otherwise, 1.