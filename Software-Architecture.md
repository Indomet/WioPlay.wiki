## Overview
WioPlay consists of mainly 4 parts; an Android phone, a Wio Terminal, and a Grove Speaker module. The phone functions mainly to communicate the song that the user selected to play and user settings to the Wio terminal, such that the Wio Terminal can send the correct song with the corresponding frequencies.
The Wio Terminal calculates the calories burnt by the user by using the accelerometer data and forwarding it to the phone such that the phone can display useful statistics.

## Components
* [Wio Terminal (with built-in accelerometer)](https://wiki.seeedstudio.com/Wio-Terminal-Getting-Started/)
* An Android phone
* [Grove - Speaker](https://wiki.seeedstudio.com/Grove-Speaker/#:~:text=The%20Grove%2D%20Speaker%20is%20a,DIY%20your%20own%20music%20box!)

## Overview of the system
![image](uploads/1f9c186b7b97f7c345d1e7b0dcb63304/image.png)

## Communication specifics
TODO write the format of how the WIO communicates with the phone 


#### Android Application

- Two methods with different purposes in `Util.java`


**objectToJSON(Object object)** - _Method for serialization converting object to string_

- Usages:
- In `NewWorkoutFragment.java` with the parameter `WorkoutManager.java`
- In `SettingsFragment.java` with the parameter `User.java`


**loadFields(Object object,JsonNode node, ObjectMapper mapper)** - _Method for deserialization converting string to object_

- Usages:
- In `WorkoutManager.java`
- In `User.java`


#### Wio terminal - Deserialization methods

- Convert string to object in `MqttConnection.h` in the following methods


- Topic: "User/Data/Change"
- `updateSettings(char json[])` --> Deserialize `User.java` object to access its variables


- Topic: "User/Workout/Start"
- `updateChart(char json[])` --> Deserialize `WorkoutManager.java` object to access its variables


- Topic: "Music/Data/Change"
- `updateSongData(char json[])` -- > Text


- Topic: "Music/Loop" --> Execution trigger
- Topic: "request/notes" --> Publish topic
- `startStreaming()` --> Text


- Topic: "Music/Song/Notes"
- `updateSong(char json[])` --> Text

- Topic: "stop/workout"
- `stopWorkout(char json[])` --> Text