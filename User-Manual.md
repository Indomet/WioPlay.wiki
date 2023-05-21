[[_TOC_]]

## Android App

The Android app is used for a multitude of use cases that contribute to the overall functionality of the experience. In the app, you can

* Play and choose music in the "Songs" tab
* Start workouts and see statistics
* Update your data to get a tailored experience

### Overview

When launching the app it will default to launching the songs tab and you will get a list of songs from our remote server sent to you automatically and you should see a similar screen to this.

![ha](uploads/4d0bdfe78a2efa06752bb29b5b2d33ad/ha.png)

## Songs tab

This is the Songs tab. Here you can see

* Calorie Coins: This is the in-app currency that is used to unlock songs
* Search bar: Use the search bar to see if your favorite song is in our song library

![ha](uploads/b189fb1f22b31814cbffb3bedc041b27/ha.png)

* List of songs: You can view the songs name, artist, length, album cover, and how many Calorie Coins you need to unlock a song

![ha](uploads/1c1ecbdec6612c9e0617bda14c5f79c3/ha.png)

### Unlocking songs

As mentioned earlier, you will use Calorie coins to unlock songs. Each new user starts off with 500 Calorie Coins to buy 2 songs to try out.

![image](uploads/ee2da333b59d623e792a310f1b78ba70/image.png)

When you click on a song you want to unlock you will be shown this popup to confirm that you want to spend your calorie coins on it. Upon confirmation, the song will be unlocked forever and you will be able to play it using the highlighted "Play" button

![ha](uploads/66695c429d53c01cf9371b7dba637360/ha.png)

### Getting more Calorie coins

In order to gather more Calorie Coins to unlock new songs with, you will have to workout and burn calories to get them. You start a workout in the Workout tab

## Workout tab

### Overview

![ha](uploads/17e1e0c426348fd4d0649c81ed593375/ha.png)

In the upper half of the workout tab, you can see a couple of valuable statistics indicated by the red marking of the above picture.

* To gather calorie coins, you first need to indicate the type of workout you are going to engage in. Generally speaking, the more challenging the workout type is, the more Calorie Coins you will acquire. However, before starting a workout, please input your data such that the WIO terminal can correctly and accurately calculate the calories you burn during a workout. To do so, please head over to the settings tab.

## Settings tab

Here just input your data in the provided fields and hit the save button.

![ha](uploads/87fe946f37841bbdc2ce9e3a8ed78540/ha.png)

**NOTE: Please make sure your WIO terminal is connected to the same broker before hitting the save button. More on this in the WIO Terminal section**

* Now that you have entered your data, choose a workout type and click on the associated button back at the workout tab

## New workout tab

Once you decide to start a new workout, you will be greeted by this screen where you can choose the duration and the calorie goal

![ha](uploads/babc697104b15e54c44c6d75613b6f75/ha.png)

* **Calorie goal:** This is your goal for the workout you are about to start. You need to be physically moving to burn the calories and achieve the goal.
* **Duration:** Indicates the length of time you will have to achieve your calorie goal. If you fail to achieve the calorie goal, then the workout will stop

### Workout tab statistics

![image](uploads/5154b9e2e8a21ef3a531a60da6b2862f/image.png)

Back to the workout tab, you can see a bunch of useful statistics after you have started the workout

* **Calories burnt progress bar:** The progress bar will let you visualize your progress of the calories burnt so far in relation to the goal you set.
* **Stopwatch:** The stopwatch will let you know how the time elapsed so far
* **Time left estimate:** This estimate will be calculated every time the terminal detects movement.

Once you achieve the calorie goal in the provided time duration, you will be greeted by this screen that pops some confetti in honor of the elbow grease you put into your workout

Pat yourself on the back champ :tada: and wipe off the sweat :muscle:

![image](uploads/70ef0d7d903738c1bac707b2b9ccc091/image.png)

## WIO Terminal

### Prerequisites

* Please ensure that you have a [Grove speaker module](https://wiki.seeedstudio.com/Grove-Speaker/) and a [Battery module](https://www.seeedstudio.com/Wio-Terminal-Chassis-Battery-650mAh-p-4756.html) that is connected to your WIO terminal and wait for the connection to be established
* Lastly, make sure you have an SD card inserted in the highlighted slot below

  ![1684675079761-removebg-preview](uploads/0617056c2c309d30909e14e2161f9199/1684675079761-removebg-preview.png)
* Alternatively, if the connection gets stuck, try restarting the terminal using the highlighted button below

  ![1684676966904](uploads/96930946c5b01d809608e65e43f8ebff/1684676966904.jpg)

### Song display

![1684675164787-removebg-preview](uploads/c6b768babb2a95d7a690377c10e37244/1684675164787-removebg-preview.png)

### Buttons

There are 3 buttons that you can use on the terminal to control the flow of the music

1. **Pause/Play button**
2. **Next song button:** Will play the next song from the library that is present on the Android phone
3. **Previous song button:** Will play the previous song from the library that is present on the Android phone Note: You can only play the next and previous songs that you unlocked in the Android phone app Note: You can only pause/resume if a song is already playing
4. **Switch:** The switch is sued to switch between the current song (if any are playing) and the burndown chart

### Burndown chart display

![ha](uploads/6da8e9924117f8c567b839684d404eb9/ha.png)This is the burndown chart. Here you can see a bunch of useful statistics that are highlighted above.

This is how it looks in the terminal

![1684675492985-removebg-preview](uploads/aed00dd84c061d3c01a32859ebe0ddf2/1684675492985-removebg-preview.png)

### End of workout display

Upon achieving your calorie goal that you indicated from the phone, you will be presented with an end screen on the WIO terminal

![1684611767023-removebg-preview](uploads/e08f262adf1e3ca88180d521af71bacd/1684611767023-removebg-preview.png)

However, if you failed to finish the workout during the timeframe given, you will be presented with this screen

![1684602502222-removebg-preview](uploads/9efa21e63dc2573a319601d8413fe953/1684602502222-removebg-preview.png)

### Working out with the WIO terminal

Once you start a workout from the Android app, just place the WIO terminal with the battery module connected in your pocket and you can start!

Then you can play songs, view the burndown chart, the current song, etc. Enjoy!