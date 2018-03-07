We will use '[command line switch](https://home-assistant.io/components/switch.command_line/)'

The script returns 1 is switcher is on, so we will need to reflect that:

```
switch:
  platform: command_line
  switches:
    switcher:
      command_on: "switcher.py -m on"
      command_off: "switcher.py -m off"
      command_state: "switcher.py -m get_state"
      value_template: '{{ value == "1" }}'
      friendly_name: Switcher
```