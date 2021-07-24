## MQTT and Home Assistant
### MQTT
The following is a list of the current MQTT topics and valid payloads supported by the YouTube API and YouTube-to-HomeAssistant bridge.  The values ```MQTT_TOPIC_SUB``` and ```MQTT_TOPIC_PUB``` will be substituted with the topics you define in the settings file.  See the [Credentials and Settings](https://github.com/Resinchem/YouTube-to-HomeAssistant/wiki/Credentials-and-Settings-Files) page for more information on defining your own MQTT topics.

*Command Topics* - issued TO the bridge to issue commands to YouTube

**None - future versions may support this feature**

*State Topics* - sent FROM the bridge to MQTT broker
TOPIC | PAYLOAD | NOTES
-------|----------|-----
```MQTT_TOPIC_PUB/subs```|```numeric```|Current number of subscribers to the channel
```MQTT_TOPIC_PUB/views```|```numeric```|Returns the total number of views for all published videos of the channel
```MQTT_TOPIC_PUB/videos```|```numeric```|Returns the total number of publicly available videos on the channel
```MQTT_TOPIC_PUB/door1/status```|```'API_OK' or 'API_FAILED'```|Status of the last API call. 
### Home Assistant

#### MQTT Discovery
MQTT Discovery is the on the development roadmap and will be implemented in the near future.  When available, sensors for each MQTT topic above will be automatically created for you in Home Assistant.  However, as of the current release, you must manually create a sensor for each desired value you wish to using in Home Assistant in your configuration.yaml file, or in a separate sensors.yaml file (if you are using a split configuration).

#### Manually creating sensors

You do **not** need to create sensors for every possible MQTT topic.  For example, if you are only interested in total subscriber count, you do not need a sensor for total views.  See the ```sensors.yaml``` file in the ```\homeassistant``` folder of this repo for example sensors.  But the basic structure for each sensor will be:

```
sensor:
  - platform: mqtt
    name: Total Subscriber Count
    state_topic: "stat/youtube/subs"  #update if you used a different topic in the Settings.h file
```

See the ```\homeassistant``` folder for more examples, including sample automations on how to use the bridge values.
