# Settings Files

A list of the settings file is as follows:
1. SIGVerseConfig / InteractiveCleanup / InteractiveCleanupConfig.json
1. SIGVerseConfig / InteractiveCleanup / InteractiveCleanupScore.txt
1. SIGVerseConfig / InteractiveCleanup / EnvironmentInfoXX.json
1. SIGVerseConfig / InteractiveCleanup / AvatarMotionXX.dat
1. SIGVerseConfig / InteractiveCleanup / PlaybackXX.dat

For configuration files of SIGVerse please refer to following website.  
https://github.com/RoboCupatHomeSim/common-unity2/wiki/SettingFiles


## InteractiveCleanupConfig.json

InteractiveCleanupConfig.json is a dedicated Interactive Cleanup settings file.

<table>
<tr><th> No </th><th> Name </th><th> Type </th><th> Example </th><th> Description </th></tr>
<tr>
  <td> 1 </td><td> teamName </td><td> string </td><td> Inter@ctive Cleanup </td>
  <td> Team Name </td>
</tr>
<tr>
  <td> 2 </td><td> sessionTimeLimit </td><td> int </td><td> 360 </td>
  <td> Time limit of each session </td>
</tr>
<tr>
  <td> 3 </td><td> maxNumberOfTrials </td><td> int </td><td> 15 </td>
  <td> Max number of the trials </td>
</tr>
<tr>
  <td> 4 </td><td> isScoreFileRead </td><td> bool </td><td> false </td>
  <td> Read InteractiveCleanupScore.txt or not. <br>
  It is for recovery in case of some failure. <br>
  <strong>true:</strong> Start from the continuation of the score file. <br>
  <strong>false:</strong> Normal mode. </td>
</tr>
<tr>
  <td> 5 </td><td> executionMode </td><td> int </td><td> 0 </td>
  <td> <strong>0: For the competition</strong> <br>
  This mode uses EnvironmentInfoXX.json and AvatarMotionXX.dat.<br>
  <strong>1: For data generation</strong><br>
  This mode generates EnvironmentInfoXX.json and AvatarMotionXX.dat. </td>
</tr>
<tr>
  <td> 6 </td><td> isAlwaysGoNext </td><td> bool </td><td> false </td>
  <td> It is for debugging. <br>
  <strong>true:</strong> Even if it failed, it goes to the next step. <br>
  <strong>false:</strong> Normal mode. </td>
</tr>
<tr>
  <td> 7 </td><td> playbackType </td><td> int </td><td> 1 </td>
  <td> Playback mode <br>
  <strong>1:</strong> Record motions of scene objects. <br>
  <strong>2:</strong> Play the recorded motions. It is debug mode. </td>
</tr>
<tr>
  <td> 8 </td><td> bgmVolume </td><td> float </td><td> 0.01 </td>
  <td> BGM Volume. (between 0 and 1)</td>
</tr>
<tr>
  <td> 9 </td><td> reduceLoadInDataGen </td><td> bool </td><td> true </td>
  <td> Reduce the load of the robot's sensor data when in data generation mode or not. <br>
  This parameter is used to avoid a lot of robot sensor data flowing and slowing down the PC performance when using VR. <br>
  <strong>true:</strong> Reduce the robot's sensor data in data generation mode. <br>
  <strong>false:</strong> Same as always. </td>
</tr>
</table>


## InteractiveCleanupScore.txt

InteractiveCleanupScore.txt is a file recording the score output by the Interactive Cleanup program.  
This file records the score for the first task on the first line and the score for the second task on the second line.

An example of the InteractiveCleanupScore.txt is as follows.

```
70
100
60
20
```

The InteractiveCleanupScore.txt file is fundamentally output to record the score, but a file already including scores can be used to start the next competitive task if isScoreFileUsed is true in InteractiveCleanupConfig.json.


## EnvironmentInfoXX.json

EnvironmentInfoXX.json is a file recording information about relocatable objects output by the Interactive Cleanup program.  
The names of objects to grasp as well as the position and orientation of the graspable objects, the position and orientation of objects for cleanup and other information are saved in the JSON format.  
**XX** in the file name is the attempt number of the task. EnvironmentInfo01.json would be the name of the file for the first attempt of a task.  
This file is generated if the execution mode (executionMode) is the data generation mode. (Described in [Advanced Execution Procedures](AdvancedExecutionProcedures))

The items in the file are as follows.

|No | Item                  | Description  |
|:-:| --------------------- | ------------ |
| 1 | taskMessage           | Task information |
| 2 | environmentName       | Environment name |
| 3 | graspingTargetName    | Target object name |
| 4 | destinationName       | Destination object name |
| 5 | graspablesPositions   | Position of the graspable objects |
| 6 | destinationsPositions | Position of the destinations |


## AvatarMotionXX.dat

AvatarMotionXX.dat is a file recording the time-series motion data of the human avatar output by the Interactive Cleanup program.  
**XX** in the file name is the attempt number of the task. AvatarMotion01.dat would be the name of the file for the first attempt of a task.  
This file is generated if the execution mode (executionMode) is the data generation mode. (Described in [Advanced Execution Procedures](AdvancedExecutionProcedures))


## PlaybackXX.dat

PlaybackXX.dat is the file recording the movement of objects during the competitive task output by the Interactive Cleanup program.  
This is a time-series data file that primarily records the position and orientation of objects that can be moved (robot, graspable objects, non-kinematic objects, etc.).
This file is used to replay and confirm the movements of the robot that have been recorded.

**XX** in the file name is the attempt number of the task. Playback01.dat would be the name of the file for the first attempt of a task.

This file is output if playbackType in InteractiveCleanupConfig.json is **1**.

If playbackType is **2** in InteractiveCleanupConfig.json, the program loads Playback00.dat to play back the robot and movement of the objects in the scene that have been recorded.  
Therefore, if you would like to replay attempt 12 of a task, rename Playback12.dat in which the information has been recorded as Playback00.dat to use that file for playback.
