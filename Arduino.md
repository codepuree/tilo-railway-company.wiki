
- [Kommunkationsschema_obere Ebene.pdf](https://github.com/user-attachments/files/17463372/Kommunkationsschema_obere.Ebene.pdf)
- [Kommunkationsschema_untere Ebene.pdf](https://github.com/user-attachments/files/17463374/Kommunkationsschema_untere.Ebene.pdf)
- [Kommunkationsschema_untere Ebene_webseite.pdf](https://github.com/user-attachments/files/17463376/Kommunkationsschema_untere.Ebene_webseite.pdf)
- [Setting up your Raspberry Pi _ Raspberry Pi Projects.pdf](https://github.com/user-attachments/files/17463377/Setting.up.your.Raspberry.Pi._.Raspberry.Pi.Projects.pdf)



# Arduino Codes

always 4 digits long.
last character acts as stop character and is always **z**.

first character can be either **r, y, x, w, a, b, c, d, e, f, g, h, i, j**.
While **a-j** acts as motor driver command and will be explained below in detail, characters **r, y, x** have special meanings.

- **r**: is used to reset the arduino. only valid command is **rstz**
- **y**: is interpreted as junction (Y) command and will execute junction()
- **x**: is interpreted as signal manipulation attempt for independet arduino nano
- **w**: Arduino will send corresponding states to connected client (raspberry pi)

![image](https://github.com/user-attachments/assets/a4c4e31d-9757-474d-8245-83f6bd0e3a5d)
![image](https://github.com/user-attachments/assets/877ea5a7-9def-4974-ae66-34145430b4ef)
![image](https://github.com/user-attachments/assets/15f6e531-64e0-4dfe-968e-77639af58cae)

## Junction
* character position 1: **a-f** will define turnout 1-6. 
* character position 2: 0 or 1 will define direction of switch (0 for straight, outer raduis, 1 for branch change, inner direction). 
* character position 3: "z" will close the command.

Example: **ya0z**, switch a/1 will no be switched and train goes straight. **ya1z**, switch a/1 will be switched and train will turn and go to branch line.

## Motor Driver
if first character is "a-j" it is interpreted as motor driver command, 25 available. valid commands are p.e. **adfz, adbz, adsz, a33z**.
- character position 0: **a-j**, defines channel 1-5, subchannel A or B, overall 25 possible
- character position 1: **d**, specify direction, followed by character position 2: **b** for backward (counterclockwise), **f** for forward (clockwise), or **s** for stop.
- character position 1 and 2: numeric number **0-99** defines drivespeed (roughly 255/99) -> see SpeedArray
- character position 3: **z** will close the command     

_Note: For channels i and j PWM not possible (digital pin only). Any speedstate (0-99) is translated to **HIGH**._


## Signal
The Signals outside the station are controlled from independet arduino nano. 
_Note: The signals inside the station are fully dependet of direction selection made by motor driver settings and can not be manually manipulated._

Signal is Sensor activated and by default will turn red for couple seconds (7), if sensors **S18, S19** will be released (for at least 200ms).
Time dependency can be override by sending a command.
- **xa0z or xa1z** to permanently turn **green off (0) or on (1)**
- **xb0z or xb1z** to permanently turn **red off (0) or on (1)**

## Send States
if first charachter is **w**, states will be send.
- **wsez**: send Sensor States.
- **wswz**: send Junction States.
- **wblz**: send Block States / Direction per Block.
- **wspz**: send Speed States per Block. 
- **wsiz**: send Signal States. 