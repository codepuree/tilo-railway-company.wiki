# PublishMessage from Script to website



## Speed Indication
**speed**
- Description: Target Speed used for Slider
- Value: int

**actualspeed**
- Description: Actual Speed used for Slider Background
- Value: int

**velocity**
- Description: calculated velocity value used for real speed indicator on map
- Value: int



## Map Content
**direction**
- Description: direction "f" or "b" to indicate (counter)clockwise on map
- Value: string

**whitesensor**
- Description: sensor number to indicate sensor which should be visualized white on map
- Value: int

**yellowsensor**
- Description: sensor number to indicate sensor which should be visualized yellow on map
- Value: int

**whiteTracks, greenSignals**
- Description: combined message to indicate which elements of track should be drawn white and which signals should turn green. if signal or track part not present in message, turn grey/black(track) or red(signal) as default value
- Value: list[string]



## Round Robin
**doroundrobin**
- Description: boolean to indicate if roundrobin active (switch slider panel)
- Value: bool

**progressCurrentTrain**
- Description: indicate progress of current train during round robin
- Value: int

**progressNextTrain**
- Description: indicate progress of next train during round robin
- Value: int



============================================================================
# functions and description

**ControlRunner**
- Description: performs an arduino loop with controlCycleDuration


**Control**
- Description: run in a short interval (main loop function)


**ControlRoundRobin**
- Description:  same as Control but with special adjustments for round robin (main function during round robin)


**PrintAll**
- Description: just a function to print status of all values


**adjustSpeed**
- Description: for Speed regulation during normal (all) modes (gets blocks with 4 strings)


**adjustSpeedPerBlock**
- Description: for Speed regulation during RoundRobin only (gets only one block


**SetBrake**
- Description: set flag to brake


**SetDirection**
- Description: sets the direction


**SetActualSpeed**
- Description: sets the speed (no speedramp, direct speed setting, for manual mode)


**SetSpeed**
- Description: sets the speed (default case, auto mode, speed ramp)


**SetTrack**
- Description: sets the track


**isDriveable**
- Description: checks wheather a train can drive and main loop can start


**allTrainsStopped**
- Description: returns boolean wheter train is stopped or not


**canSwitch**
- Description: will return if allowed to send switches depending from train position (sensor released). llow setSwitches only at specific locations of track (most far away) to operate secure.


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


