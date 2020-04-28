Now that you've built your circuit, you want to set up your HomeAssistant server!

There are many ways to set it up, however I chose to do it on a Raspberry Pi 3.

You will need:
* Raspberry Pi 
* Micro SD Card/Reader
* Display/HDMI/Keyboard (if you don't want to run headless)
* Power Supply
* Ethernet cable (optional)

The makers of HomeAssistant have made a great guide [here](https://www.home-assistant.io/getting-started/). Follow these steps and you will be ever closer to your smart blinds! (Make sure to continue to the Onboarding page and follow those steps as well)

Tips:
* Pretty much any model RPi will do after the RPi 3, it doesn't have to be the newest model
* If setting up with HassIO and Raspberry Pi, make sure to update the DNS settings. Log in directly to the Raspberry Pi with "root" as the user (no password required), or access the Terminal addon from the Supervisor tab. Once logged in, type `ha dns update` when logged in. Restart the HomeAssistant server and ensure that weather data is being properly read from the default weather UI.
* IF YOU DO NOT SEE WEATHER DATA BEING PROPERLY READ, YOUR HOME ASSISTANT IS NOT ABLE TO SEND/PUBLISH ANYTHING, ESPECIALLY NOT TO THE MQTT TOPIC!!!