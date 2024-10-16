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
## functions and description

# C O N T R O L / M A I N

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


# M E N U

**SwitchDoCircle**
- Description: will always synchronize in- and outbound switch and set command to switch closed circles to turnouts


**SetSimpleMode**
- Description: manual mode, no speed ramp, take over all inputs as set, comparable with usual controls via input unit for model railways, no smarts


**SetAuto**
- Description: stop all trains if trains are moving, disable round robin, set auto to active, disable manual mode. no effect for Round Robin, Round Robin can override


**SwitchRandomDirection**
- Description: do as described in title


**SwitchRandomTrack**
- Description: do as described in title


**SwitchRandomRounds**
- Description: do as described in title


**SetMaxRoundsInt**
- Description: do as described in title


**SetMinRoundsInt**
- Description: do as described in title


**SwitchRoundRobin**
- Description: enables roundrobin, sends message to website to change visuals


**SwitchLightTunnel**
- Description: will turn on the service light in tunnel and back of station wall (lower level

# B L O C K S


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


