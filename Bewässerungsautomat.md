![Alt text](Images/Bewaesserungsautomat_header.png?raw=true "Title")

#### Inhalt
raspberry pi, Bewässerung, Automat, Pumpe, Wasser, Steuerung, Python, L298D, DC-Motor, Schlauchpumpe

#### Motivation
+ Die Schulferien fangen an!?    

#### Das brauchst Du:
##### Auf jeden Fall!
* Raspberry pi
* Schlauchpumpe
* Motorsteuerung (z.B. L298D)
* Wasserreservoir
##### Optional
* Pi Gehäuse
* Tastatur
* Maus
* Monitor
* Messbecher

#### 1. Entwicklungsumgebung für den pi
Der [raspberry Pi (Pi)](https://www.raspberrypi.org/), ist eine kleine [Leiterplatte](https://de.wikipedia.org/wiki/Leiterplatte), mit einem [Prozessor](https://de.wikipedia.org/wiki/Prozessor), [Arbeitsspeicher](https://de.wikipedia.org/wiki/Random-Access_Memory) und einigen Schnittstellen für die Kommunikation mit der Umwelt. Um diesen Computer einzurichten benötigts Du eine Entwicklungsumgebung. Also irgendeinen Art wie Du mit dem Pi interagieren kannst. 
Eine Anleitung dafür findest du hier:
* https://projects.raspberrypi.org/en/pathways/getting-started-with-raspberry-pi

#### 2. Install Circuit Python


To controll the pump we have to write some code. To make this a lot easier 


#### 3. Schaltplan / Circuit
Um den Motor von von dem Pi zu steuern musst du einen Schaltkreis aufbauen. Der Prozessor in dem Pi arbeitet mit einer Spannung von XX V und kann maximal einen Strom von XX über seine 
![Alt text](Images/Schaltplan_Bewaesserungsautomat.PNG?raw=true "Title")

#### 4. Programm
Lets write a Programm, that turns on the pump for a specified time and than turns it of again. 

```python
# includes
import time
import board.io

# variablen
pumpPIN = 26 # The physical pin, which the motor controller IC is connected to
pumpTime = 2 # sec
milliLiter = 2 

faktor = 1,003


def pump(time):
    time
    ml = ml

```

### soil sensor
https://www.youtube.com/watch?v=udmJyncDvw0


### pump
https://www.thingiverse.com/thing:454702