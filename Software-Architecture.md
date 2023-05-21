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

- We have a reusable method for serialization in Util.java: `objectToJSON(Object object)` that converts an object to a string


- We have a reusable method for deserialization in Util.java: `loadFields(Object object,JsonNode node, ObjectMapper mapper)`


- This method is used in two classes for two different purposes
- 


##### NewWorkoutFragment.java

- Object type: WorkoutManager.java


##### SettingsFragment.java

- Object type: User.java


#### Wio terminal

- Deserialization: Convert string to object