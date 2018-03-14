The script requires 4 parameters in order to function.  
3 of them can be found in Switcher packets sent when controlling the device.

**Requirements:**
* Android device, connected to Switcher
* [Packet Capture](https://play.google.com/store/apps/details?id=app.greyshirts.sslcapture&hl=en) app
* `pypcapfile` package for python (`pip install pypcapfile`)

Once you got all of the above, **follow the instructions below**:

1. Start the app, click the Play button with the '1' next to it.
2. Write 'Switcher' and select the Switcher app.
The recording has now started (you can see the stop button on the app top bar)
3. Open Switcher app, select the required device and turn it On, wait something like 10 seconds and turn it Off.
4. Go back to Packet Capture app and click the stop button.
5. Click the last created item (most recent date and time)
6. You should see a few sessions, look for a session with a few KB sent to port 9090:
![](https://github.com/sagilo/pyswitcherv2/blob/master/.github/images/create_pcap_tutorial/select_session4.png?raw=true)  
To make sure you chose the correct session, look for 'ISRAEL' or something similar in the first or second packet
7. Click the menu button and save as pcap file
![](https://github.com/sagilo/pyswitcherv2/blob/master/.github/images/create_pcap_tutorial/save_pcap4.png)
8. Copy the pcap file to the same directory as the script
9. Run the script with `-m parse_pcap_file -f file_name.pcap`
10. If you followed all the steps you should now see your device id, phone id and device pass, `credentials.json` was also updated with the values
11. You should now update `credentials.json` with the Switcher local IP and you are good to go.