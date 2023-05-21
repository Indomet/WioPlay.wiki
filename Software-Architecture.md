## Overview
WioPlay consists of mainly 4 parts; an Android phone, a Wio Terminal, and a Grove Speaker module. The phone functions mainly to communicate the song that the user selected to play and user settings to the Wio terminal, such that the Wio Terminal can send the correct song with the corresponding frequencies.
The Wio Terminal calculates the calories burnt by the user by using the accelerometer data and forwarding it to the phone such that the phone can display useful statistics.

## Components
* [Wio Terminal (with built-in accelerometer)](https://wiki.seeedstudio.com/Wio-Terminal-Getting-Started/)
* An Android phone
* [Grove - Speaker](https://wiki.seeedstudio.com/Grove-Speaker/#:~:text=The%20Grove%2D%20Speaker%20is%20a,DIY%20your%20own%20music%20box!)

## Overview of the system
![image](uploads/1f9c186b7b97f7c345d1e7b0dcb63304/image.png)

## Overview of MQTT-topics
![SystemsDevelopmentDiagram1](uploads/cda60079e2c020c00acce363f0d567ac/SystemsDevelopmentDiagram1.png)

## Communication specifics

#### Android Application

- The communication is heavily relient on the the following reusable methods in `Util.java`:

**objectToJSON(Object object)** - _Method for serialization converting object to string_

Usages:
- In `NewWorkoutFragment.java` with the parameter `WorkoutManager.java`
- In `SettingsFragment.java` with the parameter `User.java`

**loadFields(Object object,JsonNode node, ObjectMapper mapper)** - _Method for deserialization converting string to object_

Usages:
- In `WorkoutManager.java`
- In `User.java`

#### Wio terminal - Deserialize upon reception of shared MQTT-topic in `MqttConnection.h`

- **Note:** All of the topics mentioned below can be found in [Overview Of MQTT Topics](#overview-of-mqtt-topics). Keep in mind that not all of our topics are documented below, but are to be further discovered in the source code.


- Topic: "User/Data/Change" --> `updateSettings(char json[])` --> Deserialize `User.java` object to access its variables


- Topic: "User/Workout/Start" --> `updateChart(char json[])` --> Deserialize `WorkoutManager.java` object to access its variables


- Topic: "Music/Data/Change" --> `updateSongData(char json[])` -- > Text


- Topic: "Music/Loop" --> Execution trigger --> `startStreaming()` --> Publish topic: "request/notes"


- Topic: "Music/Song/Notes"
- `updateSong(char json[])` --> Text

- Topic: "stop/workout"
- `stopWorkout(char json[])` --> Text