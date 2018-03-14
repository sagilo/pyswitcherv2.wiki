### Requirements
* Android device with Switcher app
* Switcher device connected on the same network as Switcher
* [Packet Capture](https://play.google.com/store/apps/details?id=app.greyshirts.sslcapture&hl=en) app

### Steps
* Open Switcher app and login
* Click 'settings' on the left menu
* Turn on the 'local' option  
![local option in settings](https://github.com/sagilo/pyswitcherv2/blob/master/.github/images/find_local_ip_tutorial/settings_local_option.png?raw=true)  
* Open Packet Capture app and click the triangle with the '1'
* Select Switcher app
* Re-Open Switcher app, go to device list and make sure it says 'local' next to the device name (if it's not, your Android device is probably not on the same network as the Switcher device)  
![Local device](https://github.com/sagilo/pyswitcherv2/blob/master/.github/images/find_local_ip_tutorial/device_list_local_tag.png?raw=true)
* Select the Switcher device and turn it ON, wait a few seconds and turn if OFF
* Open Packet Capture app, click the top most session (should have the time of a few seconds back from now)
* The Switcher local IP should be mentioned in one of the sessions, it's usually 192.168.x.x or 10.0.x.x  
![Local IP in sessions list](https://github.com/sagilo/pyswitcherv2/blob/master/.github/images/find_local_ip_tutorial/local_ip_sessions_list.png?raw=true)
* Update 'credentials.json' file with the local IP you have found (without the ':9957')