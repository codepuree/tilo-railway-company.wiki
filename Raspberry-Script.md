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


**setBlocksDirection**
- Description: sets the direction for all blocks


**setBlocksSpeed**
- Description: sets the speed for all blocks


**setBlockSpeed**
- Description: sets the speed for one block (used in RoundRobin)


**setSwitches**
- Description: sets all switches for inbound and outbound direction


**getBlock**
- Description: return block letter for direction and speed (a,b,c,d,f,g and so on)


**getSwitchLocation**
- Description: return "o" or "w" to decide which switches should operate


**getInactiveBlocks**
- Description: returns a string of inactive blocks, based on allBlocks defined in the begin of  B L O C K S  section


**resetInactiveBlocks**
- Description: set all inactive blocks to speed = 0 and direction 's'


**blockClear**
- Description: returns if train can safely leave the station


# A U T O M A T I C

**setRandomRounds**
- Description: sets a random amount of rounds between minRounds and maxRounds


**setRandomDirection**
- Description: sets a random Direction


**setOrderTrack**
- Description: sets a ordered Track. a -> b -> c -> d -> a


**velocity**
- Description: is the main function to measure alls velocitys for the sensors


**getVelocity**
- Description: measures velocity between sensprs


**averageSpeed**
- Description: calculates mean of last values (depends on length of average list)


**averageSpeedExcludeOutliers**
- Description: same as Average Speed but exlude largest Outlier


**resetAutoFlags**
- Description: reset all Flags for Automatic Mode.


# S E N S O R S

**getSensors**
- Description: receive list of Sensors, reverse order if needed and cut it to length


**getDistances**
- Description: receive list of Sensors, revere order if needed and cut it to length


**setSensorList**
- Description: creates depending on actual blocks the sensor list with defined order referring distances


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


****
- Description: 


